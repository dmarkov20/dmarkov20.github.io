---
title: "Working with ZIP and tar.gz archives in Java"
description: "What happens to an executable script and a private configuration file after a round trip through JDK ZIP, Commons Compress ZIP, and tar.gz?"
categories: [Java, Archives]
tags: [zip, tar, gzip, zipfs, commons-compress, posix]
toc: true
---

## How it started

I was working on a tool that needed to pack a directory into an archive and restore it later. The files came back with the right contents. Then I noticed that some of their Unix permissions had changed.

What I wanted to know was where I'd lost them. Was it when I wrote the archive, or when I unpacked it?

I put together a small example with a shell script and a private configuration file. I started with the ZIP APIs in the JDK, tried the same thing with Apache Commons Compress, and then used the same directory to make a `.tar.gz`. For each one I checked the original files, the entries in the archive, and the files I got back.

## The directory I used

I gave `bin/run.sh` mode `0750`, with execute bits for the owner and group. For `conf/app.properties` I used `0600` so only the owner had read and write permission. The directory also had a small JSON file I could look up by name, an empty directory, and a filename with accented characters.

```text
bin/run.sh            0750   prints "diagnostics ready"
conf/app.properties   0600   contains log.level=info
summary.json                 {"ok":true}
empty/                       an empty directory
notes/résumé.txt             a UTF-8 filename and contents
```

Here's what made me look more closely. I took one ZIP that already contained the right permissions and unpacked it twice on macOS, under the same `0022` umask. I got these results on both JDK 21 and JDK 25.

| Reader | `bin/run.sh` | `conf/app.properties` |
| --- | --- | --- |
| JDK `ZipInputStream` | `0644` | `0644` |
| JDK zipfs, explicit permission restore | `0750` | `0600` |

Every byte matched in both cases. With the streaming reader, the new script had no execute bits and the config had picked up group and other read bits. The permissions I wanted were already in the ZIP.

All three examples use this directory. Each reader checks the output paths and unpacks into a fresh private directory. [Example files and extraction code](https://github.com/dmarkov20/engineering-examples/tree/main/java/archives/shared/src/main/java/examples/archives)

## Creating and reading a ZIP with the JDK

For the first version I used `ZipOutputStream`. I created a `ZipEntry` for each path and copied the file contents into the stream. I added an entry ending in `/` for each directory so that `empty/` would survive the round trip.

```java
var entry = new ZipEntry(directory ? name + "/" : name);
entry.setMethod(ZipEntry.DEFLATED);
zip.putNextEntry(entry);
if (!directory) {
    Files.copy(path, zip);
}
zip.closeEntry();
```

There's a small difference between the JDK's two ZIP readers that you can see with `summary.json`. Its contents are `{"ok":true}`, exactly 11 UTF-8 bytes with no trailing newline.

I let the writer calculate the size and CRC as it compressed the entry. When `ZipInputStream` reached the local header, `getSize()` returned `-1`. The size was in a data descriptor after the compressed bytes. Once I'd read the entry to the end, the same call returned `11`.

If I only want `summary.json`, I can open the ZIP with `java.util.zip.ZipFile` and ask for the entry by name. This reader uses the central directory, where the writer has already recorded the size. Here I got `11` before reading a single byte of the file.

```java
try (var zip = new java.util.zip.ZipFile(archive.toFile(), UTF_8)) {
    ZipEntry entry = zip.getEntry("summary.json");
    long size = entry.getSize();       // 11, before opening the entry
    try (var data = zip.getInputStream(entry)) {
        return new NamedSummary(size, new String(data.readAllBytes(), UTF_8));
    }
}
```

I also wanted to try changing one file. I opened a copy of the ZIP as a file system with `jdk.zipfs`, called `Files.writeString` on `/summary.json`, and closed the file system. Reading it back gave me `{"ok":false}` in the copy. The original still contained `{"ok":true}`. [Updating an entry in the JDK example](https://github.com/dmarkov20/engineering-examples/blob/main/java/archives/jdk-zip/JdkZip.java#L139-L146)

## Where do the ZIP permissions go?

The `ZipOutputStream` code above never asks for the source permissions. To separate the writer's behaviour from the reader's, I closed the stream, reopened `diagnostics.zip` with `jdk.zipfs` and set the permissions on each entry.

```java
Path entry = fs.getPath("/", ArchiveFixture.name(source, path));
Files.setAttribute(entry, "zip:permissions", Files.getPosixFilePermissions(path));
```

When I closed the ZIP file system, those bits were in the external attributes in the central directory. That explains the first row of the table. `ZipInputStream` reads the local headers. My extractor copied the bytes into new files, which got the usual `0644` mode on this machine.

For the second row I opened the same ZIP with `jdk.zipfs` and asked for the `zip:permissions` attribute. I wanted to know whether the writer had actually recorded a mode. This attribute gives me `null` when there isn't one. [Reading the stored ZIP mode](https://github.com/dmarkov20/engineering-examples/blob/main/java/archives/jdk-zip/JdkZip.java#L88-L102)

```java
var permissions = (Set<PosixFilePermission>) Files.getAttribute(entry, "zip:permissions");
return permissions == null ? null : Modes.bits(permissions);
```

On a POSIX destination I can then copy the bytes and apply the mode to the new file. The example also records the value so the tests can compare what was in the archive with what ended up on disk. If the mode is missing, this version keeps the permissions the new file received when it was created. [File extraction helper](https://github.com/dmarkov20/engineering-examples/blob/main/java/archives/shared/src/main/java/examples/archives/Extraction.java#L62-L71)

```java
Path path = fileTarget(name);
Files.copy(data, path);
if (mode != null) {
    storedModes.put(ArchiveFixture.name(root, path), mode);
    if (posix) {
        Files.setPosixFilePermissions(path, Modes.permissions(mode));
    }
}
```

### What about `COPY_ATTRIBUTES`?

I wondered whether `Files.copy(entry, target, COPY_ATTRIBUTES)` would save me that last step. For this test I changed the script to `0700`, the config to `0640` and the `bin/` directory to `0710`. I made two ZIPs, one with these modes and one without them. Then I moved the source directory aside and unpacked each ZIP into a fresh directory. [The ZIP tests](https://github.com/dmarkov20/engineering-examples/blob/main/java/archives/jdk-zip/JdkZipTest.java)

| ZIP modes | Reader | Script | Config | `bin/` |
| --- | --- | --- | --- | --- |
| Stored | Explicit restore | `0700` | `0640` | `0710` |
| Stored | Stream | `0644` | `0644` | `0755` |
| Stored | Copy, default view | `0644` | `0644` | `0755` |
| Stored | Copy, POSIX view | `0700` | `0640` | `0755` |
| Absent | Explicit restore | `0644` | `0644` | `0755` |
| Absent | Copy, POSIX view | `0777` | `0777` | `0755` |

The `bin/` column caught my eye first. Even when the POSIX-view copy restored both file modes, the directory came back as `0755`. My code only calls `COPY_ATTRIBUTES` on regular files. It creates the directories with `Files.createDirectories`. The explicit reader sets their permissions after writing the children, which is how it got `0710` back. Which attributes `Files.copy` transfers also depends on the file system providers.

The last row was the one I hadn't expected. For the ZIP without stored modes, `zip:permissions` returned `null` for both files and for `bin/`. The JDK 21 and 25 documentation lists `0640` (`rw-r-----`) as the fallback for the POSIX view when an entry has no stored permissions. With `enablePosixFileAttributes=true` and `defaultPermissions` unset, I got `0777` for all three entries on both JDKs. The copy applied those bits to both files, including the config. My explicit reader left both files at `0644` under the same umask.

For my reader, `null` is useful information. It lets me tell a missing mode from an actual `0777` that someone wrote into the ZIP. The POSIX view can supply a fallback in the first case.

I also checked when this became available. The ZIP file system has supported a POSIX attribute view since JDK 14. JDK 25 added `accessMode`, which lets me open the whole ZIP file system as `readOnly` or `readWrite`. The individual entries keep their own permissions.

I reopened this ZIP because I'd started with `ZipOutputStream`. For a new ZIP on disk, I can pass `Map.of("create", "true")` to `FileSystems.newFileSystem`, copy the files, and set `zip:permissions` on each entry as I go. That takes one pass over the source directory.

## Writing ZIP permissions with Commons Compress

With Commons Compress I can call `setUnixMode()` on a `ZipArchiveEntry` just before I pass it to `ZipArchiveOutputStream`. The mode includes the file type as well as the nine permission bits from the source path.

```java
int type = directory ? UnixStat.DIR_FLAG : UnixStat.FILE_FLAG;
entry.setUnixMode(type | mode);
```

On the way back I used Apache's `ZipFile`. It reads the Unix mode from the central directory. For a Unix entry, masking with `0777` gives me the owner, group and other permission bits to apply to the extracted file. [Commons ZIP example](https://github.com/dmarkov20/engineering-examples/blob/main/java/archives/commons-zip/src/main/java/examples/archives/CommonsZip.java)

```java
import org.apache.commons.compress.archivers.zip.ZipFile;

// Inspect the Unix entry written above.
try (ZipFile zip = ZipFile.builder().setPath(archive).get()) {
    ZipArchiveEntry script = zip.getEntry("bin/run.sh");
    int permissions = script.getUnixMode() & 0777;  // 0750
}
```

This gave me `0750` for the script and `0600` for the config. If I needed an AES-encrypted ZIP, I'd also look at Zip4j. [Zip4j documentation](https://github.com/srikanth-lingala/zip4j#features)

## Trying the same directory as `.tar.gz`

TAR puts the name, size and mode in a header before each file's data. That means I can read its permissions as I work through the archive in order. GZIP compresses the resulting TAR stream. I used Commons Compress for the TAR entries and the JDK's `GZIPOutputStream` underneath.

I enabled two pax options before writing the first entry. One handles long paths, and the other covers names such as `notes/résumé.txt`.

```java
tar.setLongFileMode(TarArchiveOutputStream.LONGFILE_POSIX);
tar.setAddPaxHeadersForNonAsciiNames(true);
```

I'd expected `new TarArchiveEntry(path, name)` to pick up the permissions along with the size. I checked the mode immediately after constructing the entry for `bin/run.sh`. The file on disk was `0750`. The new entry was `0644` on both runs with Commons Compress 1.28.0. I had to set the mode myself before writing the TAR header. [TarArchiveEntry source](https://commons.apache.org/proper/commons-compress/apidocs/src-html/org/apache/commons/compress/archivers/tar/TarArchiveEntry.html) · [TAR writer](https://github.com/dmarkov20/engineering-examples/blob/main/java/archives/tar-gz/src/main/java/examples/archives/TarGz.java)

```java
Integer mode = Modes.read(path);
TarArchiveEntry entry = initialEntry(path, name, directory, mode);
if (mode != null) {
    entry.setMode(mode);
}
tar.putArchiveEntry(entry);
if (!directory) {
    Files.copy(path, tar);
}
tar.closeArchiveEntry();
```

To unpack it, I passed the JDK's `GZIPInputStream` to `TarArchiveInputStream` and read `entry.getMode() & 0777` from each header. I applied each file's mode after copying its bytes and set directory modes last, starting with the deepest directory.

I also tried a tarball that GNU tar had created from `.`. Its first entry, `./`, described the source root and had mode `0755`. The reader skipped that marker, so the private destination stayed at `0700`. Inside it, `bin/` came back as `0710`, the script as `0750`, `conf/` as `0700` and the config as `0600`. A separate test sent a 129-byte nested path through the Java writer and reader. The full name, the contents and mode `0640` all survived. [TAR tests](https://github.com/dmarkov20/engineering-examples/blob/main/java/archives/tar-gz/src/test/java/examples/archives/TarGzTest.java)

## The examples

I ran the three examples on macOS 26.6.2 (25G83), arm64, on APFS with umask `0022`. Oracle JDK `21.0.12.1+1-LTS-4` and `25.0.5.0.3+1-LTS-2` gave the same results. For the Apache examples I used Maven 3.9.11 and Commons Compress 1.28.0.

These are the results for the original directory. Each pair of modes is **script / config**. A content pass means all four files matched byte for byte and all eight paths had the expected type. As before, the `COPY_ATTRIBUTES` rows are for regular files.

| Writer | Reader | In archive | Extracted | Contents |
| --- | --- | --- | --- | --- |
| JDK + zipfs | `ZipInputStream` | `0750 / 0600` | `0644 / 0644` | Pass |
| JDK + zipfs | zipfs, explicit restore | `0750 / 0600` | `0750 / 0600` | Pass |
| JDK + zipfs | Copy, default view | `0750 / 0600` | `0644 / 0644` | Pass |
| JDK + zipfs | Copy, POSIX view | `0750 / 0600` | `0750 / 0600` | Pass |
| Commons ZIP | Apache `ZipFile` | `0750 / 0600` | `0750 / 0600` | Pass |
| TAR + GZIP | `TarArchiveInputStream` | `0750 / 0600` | `0750 / 0600` | Pass |

I checked the archives themselves with `zipinfo -l` and `tar -tvzf`. All three listings showed `rwxr-x---` for the script and `rw-------` for the config. To run the same comparison from the repository root, use the two commands below. [Examples and toolchain instructions](https://github.com/dmarkov20/engineering-examples/tree/main/java/archives)

```sh
java/archives/examples.sh run all
java/archives/examples.sh test all
```

## Final thoughts

For the tool I started with, I'd use `jdk.zipfs` for ZIP. Preserving the permissions took two steps. I had to write each source mode into the archive, and my extractor had to apply it to the file it created. Once I did both, the script came back as `0750` and the config as `0600` on JDK 21 and 25.

If `zip:permissions` returns `null`, the archive can't tell me what the original mode was. For a file the tool knows should be private, such as `conf/app.properties`, I'd set `0600` explicitly. That's a decision the tool can make even when the writer left the permissions out.

For an ordinary ZIP of logs, the JDK streams are enough. For one file by name, I'd use `java.util.zip.ZipFile`. If I'm writing a ZIP to an output stream and need to set Unix modes, I'd use Commons Compress for `ZipArchiveEntry.setUnixMode()`. I'd also use its TAR API for `.tar.gz`, where each entry carries its mode in the header.

The test I'd keep unpacks the archive with the reader my tool actually uses. It compares the file contents with the originals and checks that `bin/run.sh` comes back as `0750` and `conf/app.properties` as `0600`.

## References

- [JDK ZipInputStream](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/zip/ZipInputStream.html) and [ZipFile](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/zip/ZipFile.html)
- [PKWARE ZIP specification](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT)
- ZIP file system attributes in [JDK 14](https://docs.oracle.com/en/java/javase/14/docs/api/jdk.zipfs/module-summary.html), [JDK 21](https://docs.oracle.com/en/java/javase/21/docs/api/jdk.zipfs/module-summary.html) and [JDK 25](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.zipfs/module-summary.html)
- [JDK 25 release notes on ZIP access mode](https://www.oracle.com/java/technologies/javase/25all-relnotes.html#JDK-8350880)
- [Files.copy documentation](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Files.html#copy(java.nio.file.Path,java.nio.file.Path,java.nio.file.CopyOption...))
- [Commons Compress ZIP guide](https://commons.apache.org/proper/commons-compress/zip.html) and [TAR guide](https://commons.apache.org/proper/commons-compress/tar.html)

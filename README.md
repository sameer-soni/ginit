# ginit

The bottom layer of Git, rebuilt in Go to understand how it works.

Underneath, Git is a key-value store: the key is a hash of the content, the value is the compressed content. ginit builds that part using only Go's standard library.

## What it does

| Command | What happens |
|---|---|
| `ginit init` | Creates `.ginit/` with `objects`, `refs/heads`, `HEAD` and `index` |
| `ginit hash-object [-w] <file>` | Prints the file's hash; `-w` also stores the object |
| `ginit cat-file -p <hash>` | Decompresses a stored object and prints it |
| `ginit add <file>` | Stores the file and records it in the index |
| `ginit status` | Shows staged, modified, deleted and untracked files |

## How a file is stored

1. Put a header in front of the content: `blob <size>\0<content>`
2. Take the SHA-1 of the whole thing. This is Git's own blob format, so the hash matches `git hash-object` (with SHA-1 and no line-ending conversion).
3. Compress it with zlib.
4. Save it at `.ginit/objects/<first 2 characters>/<other 38>`

Same content, same hash, so identical files are stored once.

## Try it

Needs Go 1.24+.

```
git clone https://github.com/sameer-soni/ginit
cd ginit
go build -o ginit .

mkdir demo && cd demo
../ginit init
echo "hello" > hello.txt
../ginit add hello.txt
../ginit status
```

## What it doesn't do

It's a learning project, not a Git replacement.

- No commits, trees, branches or history.
- The index is plain text, not Git's binary format.
- Only simple paths like `file.txt`, without spaces. No `./`, `../` or absolute paths.
- Adding a changed file again adds a second index line instead of replacing the first, so `status` can list it twice.
- `cat-file -p` prints the `blob <size>` header too. Git hides it.

> This is the documentation for Bük v3.x.x. The latest stable version of the 3.x branch is `v.3.1.3`

---

## About Bük
> A markdown based documentation generator.

Bük is a fast and simple markdown based static site generator geared towards documentation.

Simply drop in your .md files in a folder, update manifest.json and you get a blazing fast wiki with an integrated fuzzy search feature.

# Quickstart

1. Get Bük

> ##### GitHub

```shell
git clone https://github.com/hang-up/buuk.git buuk
git checkout v3.1.3
npm install
```

> ##### NPM

```shell
npm install buuk@3.1.3

# safely move buuk out of node_modules since it's not supposed to be a dependency.
# then install dependencies
mv node_modules/buuk . && cd buuk  && npm install
```
> **(Optional) Version controlling your documents**

If you need to version control your documents, you can:
- [Fork](https://help.github.com/articles/fork-a-repo/) this repository and then sync it whenever a new release becomes available.
- Change the remote after creating an empty repo on your github account: 

```shell
git remote set-url origin https://github.com/YOUR OWN USER NAME/buuk.git
```

---

2. Drop your markdown files in `static/docs`.
3. Update `static/manifest.json`
4. Finally:
```shell
npm run build
# outputted files will be in /dist
```

#### **Refer to Usage/manifest.json to learn more about file naming conventions.** 
-----------


## Testing

`npm run dev` - opens a webserver on localhost:8000 with HMR 

## Outputted files
Built files are meant to be served over an HTTP server. For example (with `local-web-server`):
```shell
npm i local-web-server -g
cd dist
# start web server inside /dist folder
ws
```

## Changelog:
Details changes for each release are documented in the [release notes](https://github.com/hang-up/buk/releases)

### Licence
MIT
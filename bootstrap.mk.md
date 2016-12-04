install missing modules

```makefile
node_modules/%/index.mk: package.json ; npm install $*
```

load fait

```makefile
-include node_modules/fait/index.mk
```

---

over to you

```makefile

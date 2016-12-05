Functions to *make* your life easier.

Add a folder to the shell `PATH`.

```makefile
define register-bin
export PATH := $(1):$(PATH)
endef
```

Add this module's npm bin to the shell `PATH`.

```makefile
define register-npm-bin
$(eval $(call register-bin, $(~module-dir)node_modules/.bin))
endef
```

Filter by match

```makefile
define filter-match
$(foreach v,$(2),$(if $(findstring $(1),$(v)),$(v),))
endef
```

Filter out by match

```makefile
define filter-out-match
$(foreach v,$(2),$(if $(findstring $(1),$(v)),,$(v)))
endef
```

Automatically create a target's folder

```makefile
make-target-dir = @mkdir -p $(@D)
```

Backwards compatibility for 1.2

```makefile
mkdir = $(make-target-dir)
```

Get variables that weren't defined at the start of the make session

```makefile
user-defined-variables = $(filter-out $(~built-in-variables), $(.VARIABLES))
```

Export given variables

```makefile
define export-variables
$(eval export ~dummy $(1))
endef
```

Provide installed version of current module

```makefile
module-version = $(shell awk -v FS=\" '/"version": ".+"/ { print $$4 }' $(~module-dir)package.json)

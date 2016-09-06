Yocto Layer for Crosswalk
============================

This layer adds the packages necessary for adding support for [Crosswalk Project](https://crosswalk-project.org/) to your Yocto distribution.

## Supported Yocto Configurations
* [Ostro™ OS XT](https://github.com/ostroproject/ostro-os-xt)

Usages
=====
### Ostro™ OS XT
Please refer to [Building Ostro™ OS XT](https://github.com/ostroproject/ostro-os-xt#building-ostro-tm-os-xt) to setup and build the base Ostro™ OS XT image. Assume the `ostro-os-xt` is checked out at `/path/to/ostro-os-xt` folder.

Checkout the `meta-crosswalk` to local folder, assuming `/path/to/meta-crosswalk`.

Add the `meta-crosswalk` layer to `/path/to/ostro-os-xt/build/conf/bblayers.conf`
```bitbake
	OSTRO_LAYERS += "/path/to/meta-crosswalk"
```

In `/path/to/ostro-os-xt/build/conf/local.conf`:

Add Crosswalk security flags configuration include file
```bitbake
    require /path/to/meta-crosswalk/conf/distro/include/ostro-xt-security-flags.inc
```

Add Crosswalk dependent recipes as supported recipes
```bitbake
    SUPPORTED_RECIPES_append = "/path/to/meta-crosswalk/conf/distro/include/ostro-xt-supported-recipes.txt"
```

Install Crosswalk into Ostro™ OS XT image
```bitbake
    OSTRO_IMAGE_EXTRA_INSTALL_append = "crosswalk"
```
License
=======
Please see the LICENSE file for more information.
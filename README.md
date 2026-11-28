# Recipes

Recipes in [Cooklang](https://cooklang.org/docs/spec/): one `.cook` file per recipe.

    @ingredient{quantity%unit}   #cookware{}   ~timer{25%minutes}

Browse them locally with [CookCLI](https://cooklang.org/cli/):

    nix run nixpkgs#cook-cli -- server .            # http://localhost:9080
    nix run nixpkgs#cook-cli -- build web _site     # static site in _site/

# Rprebasso for WebR

To build the [Rprebasso](https://github.com/ForModLabUHel/Rprebasso) R package for [WebR](https://docs.r-wasm.org/webr/latest/), in order to run it in browser (client side) using [WebAssembly](https://webassembly.org/) (Wasm), we use [`addnab/docker-run-action`](https://github.com/addnab/docker-run-action) to run [`rwasm::add_pkg()`](https://r-wasm.github.io/rwasm/) inside the [`ghcr.io/r-wasm/webr:main`](https://github.com/r-wasm/webr/pkgs/container/webr) Docker image. This publishes in GitHub Pages a CRAN-like repository for WebR packages, containing just Rprebasso. This required enabling GitHub Pages in the repo settings: GitHub pages -> Build and deployment -> Source: GitHub Actions.

# Using Rprebasso with WebR

To install Rprebasso in [interactive WebR](https://webr.r-wasm.org/latest/):

```R
install.packages(
  'Rprebasso', 
  repos = c(
    'https://hamk-uas.github.io/Rprebasso-WebR/',
    'https://repo.r-wasm.org/'
  )
)
library(Rprebasso)
```

or to use it from client-side JavaScript:

```JS
const webR = await import('https://webr.r-wasm.org/latest/webr.mjs').then(
  async ({ WebR }) => {
    const webR = new WebR();
    await webR.init();
    return webR;
  }
);

await webR.installPackages(packages="Rprebasso", {repos: ['https://hamk-uas.github.io/Rprebasso-WebR/', 'https://repo.r-wasm.org/']});
await webR.evalR('library(Rprebasso)');
```

The function [`prebas`](https://rdrr.io/github/ForModLabUHel/Rprebasso/man/prebas.html) can then be called using R syntax:

```JS
await webR.evalR('prebas(ARGUMENTS)');
```

or directly from JavaScript:

```JS
prebas = await webR.evalR('prebas');
prebas(ARGUMENTS)
```

replacing `ARGUMENTS` with your own arguments.
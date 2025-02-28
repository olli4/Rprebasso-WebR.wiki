# Rprebasso for WebR

To build the [Rprebasso](https://github.com/ForModLabUHel/Rprebasso) R package for [WebR](https://docs.r-wasm.org/webr/latest/), in order to run it in browser (client side) using [WebAssembly](https://webassembly.org/) (Wasm), we use the GitHub action [deploy-cran-repo.yml](https://github.com/r-wasm/actions/blob/main/.github/workflows/deploy-cran-repo.yml) from [GitHub Actions for working with R and WebAssembly](https://github.com/r-wasm/actions/tree/main), configured with `packages: .` and `compress: true`. This publishes in GitHub pages a CRAN-like repository for WebR packages, containing just Rprebasso. This required enabling GitHub Pages in the repo settings: GitHub pages -> Build and deployment -> Source: GitHub Actions.

# Using Rprebasso with WebR

To install Rprebasso in [interactive WebR](https://webr.r-wasm.org/latest/):

```R
install.packages(
  'Rprebasso', 
  repos = c(
    'https://olli4.github.io/Rprebasso-WebR/',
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

await webR.installPackages(packages="Rprebasso", {repos: ['https://olli4.github.io/Rprebasso-WebR/', 'https://repo.r-wasm.org/']});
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

# ...But does it work?

Currently, running `prebas` in interactive WebR results in an error:

```
fatal Fortran runtime error(/tmp/RtmpTpdh3j/file1afd19a8/Rprebasso/src/A_routines.f90:2380): Internal error: RUNTIME_CHECK(TypeCode(CAT, KIND) == x.type()) failed at /root/flang-wasm/llvm-project/flang/runtime/reduction-templates.h(84)
Aborted()
```
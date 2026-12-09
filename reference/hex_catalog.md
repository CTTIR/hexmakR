# Browse the CTTIR v5 identities

The registry includes 36 R packages, five companion apps, two suites and
the CTTIR organisation identity. Exact spelling and case are preserved.

## Usage

``` r
hex_catalog(family = NULL)
```

## Arguments

- family:

  Optional family key used to filter the registry.

## Value

A data frame with identity, repository, family, symbol, kind and source.

## Examples

``` r
hex_catalog()
#>               name            repo     family          symbol          kind
#> 1         molpathR        molpathR   clinical        molpathR     R package
#> 2           pressR          pressR   clinical          pressR     R package
#> 3          scimagR         scimagR   clinical         scimagR     R package
#> 4      zhncommandR     zhncommandR   clinical     zhncommandR     R package
#> 5       brainwritR      brainwritR   evidence      brainwritR     R package
#> 6          delphyr         delphyR   evidence         delphyr     R package
#> 7        researchR       researchR   evidence       researchR     R package
#> 8          scimapR         scimapR   evidence         scimapR     R package
#> 9       inferguidR      inferguidR    methods      inferguidR     R package
#> 10           songR           songR    methods           songR     R package
#> 11          sorenR          sorenR    methods          sorenR     R package
#> 12         bambamR         bambamR      omics         bambamR     R package
#> 13      qviewparsR      qviewparsR      omics      qviewparsR     R package
#> 14           cttiR           cttiR   platform           cttiR     R package
#> 15         harbouR         harbouR   platform         harbouR     R package
#> 16         hexmakR         hexmakR   platform         hexmakR     R package
#> 17         reflowR         reflowR   platform         reflowR     R package
#> 18         themakR         themakR   platform         themakR     R package
#> 19        dynasimR        dynasimR simulation        dynasimR     R package
#> 20       sandtablR       sandtablR simulation       sandtablR     R package
#> 21         shieldR         shieldR simulation         shieldR     R package
#> 22     bloodspottR     bloodspottR    spatial     bloodspottR     R package
#> 23     cellreportR     cellreportR    spatial     cellreportR     R package
#> 24       cellspecR       cellspecR    spatial       cellspecR     R package
#> 25       gatekeepR       gatekeepR    spatial       gatekeepR     R package
#> 26       mssrscopR       mssrscopR    spatial       mssrscopR     R package
#> 27      phenoscapR      phenoscapR    spatial      phenoscapR     R package
#> 28        qupflowR        qupflowR    spatial        qupflowR     R package
#> 29        segmantR        segmantR    spatial        segmantR     R package
#> 30         cuvis.r         cuvis.r   spectral         cuvis.r     R package
#> 31   hyperannotatR   hyperannotatR   spectral   hyperannotatR     R package
#> 32       hypermodR       hypermodR   spectral       hypermodR     R package
#> 33 hyperspectaculR hyperspectaculR   spectral hyperspectaculR     R package
#> 34     hyperspectR     hyperspectR   spectral     hyperspectR     R package
#> 35        libscanR        libscanR   spectral        libscanR     R package
#> 36         tivis.r         tivis.r   spectral         tivis.r     R package
#> 37           CTTIR         .github      brand           CTTIR  Organisation
#> 38       argus-one       argus-one   evidence       argus-one Companion app
#> 39 attaclone-dedup attaclone-dedup   evidence attaclone-dedup Companion app
#> 40 metadata-mender metadata-mender   evidence metadata-mender Companion app
#> 41       pwa-quest       pwa-quest   evidence       pwa-quest Companion app
#> 42    shinylaunchR    shinylaunchR   platform    shinylaunchR Companion app
#> 43       hyperloom                   spectral       hyperloom         Suite
#> 44       phenoloom                    spatial       phenoloom         Suite
#>                                                                     source
#> 1                  https://github.com/CTTIR/molpathR/blob/main/DESCRIPTION
#> 2                    https://github.com/CTTIR/pressR/blob/main/DESCRIPTION
#> 3                   https://github.com/CTTIR/scimagR/blob/main/DESCRIPTION
#> 4               https://github.com/CTTIR/zhncommandR/blob/main/DESCRIPTION
#> 5                https://github.com/CTTIR/brainwritR/blob/main/DESCRIPTION
#> 6  https://github.com/CTTIR/delphyR/blob/main/packages/delphyr/DESCRIPTION
#> 7                 https://github.com/CTTIR/researchR/blob/main/DESCRIPTION
#> 8                   https://github.com/CTTIR/scimapR/blob/main/DESCRIPTION
#> 9                https://github.com/CTTIR/inferguidR/blob/main/DESCRIPTION
#> 10                    https://github.com/CTTIR/songR/blob/main/DESCRIPTION
#> 11                   https://github.com/CTTIR/sorenR/blob/main/DESCRIPTION
#> 12                  https://github.com/CTTIR/bambamR/blob/main/DESCRIPTION
#> 13               https://github.com/CTTIR/qviewparsR/blob/main/DESCRIPTION
#> 14                    https://github.com/CTTIR/cttiR/blob/main/DESCRIPTION
#> 15                  https://github.com/CTTIR/harbouR/blob/main/DESCRIPTION
#> 16                  https://github.com/CTTIR/hexmakR/blob/main/DESCRIPTION
#> 17                  https://github.com/CTTIR/reflowR/blob/main/DESCRIPTION
#> 18                  https://github.com/CTTIR/themakR/blob/main/DESCRIPTION
#> 19                 https://github.com/CTTIR/dynasimR/blob/main/DESCRIPTION
#> 20                https://github.com/CTTIR/sandtablR/blob/main/DESCRIPTION
#> 21                  https://github.com/CTTIR/shieldR/blob/main/DESCRIPTION
#> 22              https://github.com/CTTIR/bloodspottR/blob/main/DESCRIPTION
#> 23              https://github.com/CTTIR/cellreportR/blob/main/DESCRIPTION
#> 24                https://github.com/CTTIR/cellspecR/blob/main/DESCRIPTION
#> 25                https://github.com/CTTIR/gatekeepR/blob/main/DESCRIPTION
#> 26                https://github.com/CTTIR/mssrscopR/blob/main/DESCRIPTION
#> 27               https://github.com/CTTIR/phenoscapR/blob/main/DESCRIPTION
#> 28                 https://github.com/CTTIR/qupflowR/blob/main/DESCRIPTION
#> 29                 https://github.com/CTTIR/segmantR/blob/main/DESCRIPTION
#> 30                  https://github.com/CTTIR/cuvis.r/blob/main/DESCRIPTION
#> 31            https://github.com/CTTIR/hyperannotatR/blob/main/DESCRIPTION
#> 32                https://github.com/CTTIR/hypermodR/blob/main/DESCRIPTION
#> 33          https://github.com/CTTIR/hyperspectaculR/blob/main/DESCRIPTION
#> 34              https://github.com/CTTIR/hyperspectR/blob/main/DESCRIPTION
#> 35                 https://github.com/CTTIR/libscanR/blob/main/DESCRIPTION
#> 36                  https://github.com/CTTIR/tivis.r/blob/main/DESCRIPTION
#> 37                                                https://github.com/CTTIR
#> 38                                      https://github.com/CTTIR/argus-one
#> 39                                https://github.com/CTTIR/attaclone-dedup
#> 40                                https://github.com/CTTIR/metadata-mender
#> 41                                      https://github.com/CTTIR/pwa-quest
#> 42                                   https://github.com/CTTIR/shinylaunchR
#> 43                                           User-specified suite identity
#> 44                                           User-specified suite identity
#>          asset_dir
#> 1         molpathR
#> 2           pressR
#> 3          scimagR
#> 4      zhncommandR
#> 5       brainwritR
#> 6          delphyr
#> 7        researchR
#> 8          scimapR
#> 9       inferguidR
#> 10           songR
#> 11          sorenR
#> 12         bambamR
#> 13      qviewparsR
#> 14           cttiR
#> 15         harbouR
#> 16         hexmakR
#> 17         reflowR
#> 18         themakR
#> 19        dynasimR
#> 20       sandtablR
#> 21         shieldR
#> 22     bloodspottR
#> 23     cellreportR
#> 24       cellspecR
#> 25       gatekeepR
#> 26       mssrscopR
#> 27      phenoscapR
#> 28        qupflowR
#> 29        segmantR
#> 30         cuvis.r
#> 31   hyperannotatR
#> 32       hypermodR
#> 33 hyperspectaculR
#> 34     hyperspectR
#> 35        libscanR
#> 36         tivis.r
#> 37     CTTIR-brand
#> 38       argus-one
#> 39 attaclone-dedup
#> 40 metadata-mender
#> 41       pwa-quest
#> 42    shinylaunchR
#> 43       hyperloom
#> 44       phenoloom
hex_catalog("spectral")
#>              name            repo   family          symbol      kind
#> 1         cuvis.r         cuvis.r spectral         cuvis.r R package
#> 2   hyperannotatR   hyperannotatR spectral   hyperannotatR R package
#> 3       hypermodR       hypermodR spectral       hypermodR R package
#> 4 hyperspectaculR hyperspectaculR spectral hyperspectaculR R package
#> 5     hyperspectR     hyperspectR spectral     hyperspectR R package
#> 6        libscanR        libscanR spectral        libscanR R package
#> 7         tivis.r         tivis.r spectral         tivis.r R package
#> 8       hyperloom                 spectral       hyperloom     Suite
#>                                                           source
#> 1         https://github.com/CTTIR/cuvis.r/blob/main/DESCRIPTION
#> 2   https://github.com/CTTIR/hyperannotatR/blob/main/DESCRIPTION
#> 3       https://github.com/CTTIR/hypermodR/blob/main/DESCRIPTION
#> 4 https://github.com/CTTIR/hyperspectaculR/blob/main/DESCRIPTION
#> 5     https://github.com/CTTIR/hyperspectR/blob/main/DESCRIPTION
#> 6        https://github.com/CTTIR/libscanR/blob/main/DESCRIPTION
#> 7         https://github.com/CTTIR/tivis.r/blob/main/DESCRIPTION
#> 8                                  User-specified suite identity
#>         asset_dir
#> 1         cuvis.r
#> 2   hyperannotatR
#> 3       hypermodR
#> 4 hyperspectaculR
#> 5     hyperspectR
#> 6        libscanR
#> 7         tivis.r
#> 8       hyperloom
```

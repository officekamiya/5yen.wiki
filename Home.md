git submodule update -i
cd fonts/noto-cjk
git config core.sparsecheckout true
cd ../../.git/modules/fonts/noto-cjk/info/
vi sparse-checkout
`NotoSansJP-Black.otf`
`NotoSansJP-Bold.otf`
`NotoSansJP-DemiLight.otf`
`NotoSansJP-Light.otf`
`NotoSansJP-Medium.otf`
`NotoSansJP-Regular.otf`
`NotoSansJP-Thin.otf`

cd fonts/noto-cjk
git read-tree -mu HEAD
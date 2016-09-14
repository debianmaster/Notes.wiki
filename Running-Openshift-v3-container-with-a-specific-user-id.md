

### Grant Service account of your project to use the anyuid

`oadm policy add-scc-to-user anyuid system:serviceaccount:myproject:default`
`oadm policy add-scc-to-group anyuid system:serviceaccount:myproject:default`

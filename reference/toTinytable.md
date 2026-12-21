# Convert `tabular` object to `tinytable` format.

Converts the output of the
[`tabular`](https://dmurdoch.github.io/tables/reference/tabular.md) and
related functions to a format consistent with the output of the
[`tt`](https://vincentarelbundock.github.io/tinytable/man/tt.html)
function, so that it can be customized using the tinytable package.

## Usage

``` r
toTinytable(table, ...)
```

## Arguments

- table:

  An object of class `tabular`.

- ...:

  Additional arguments to pass to
  [`tt`](https://vincentarelbundock.github.io/tinytable/man/tt.html).

## Value

An object of class `tinytable`, suitable for passing to functions in the
tinytable package. These tables can be exported to several formats,
including LaTeX, HTML, Markdown, Word, Typst, PDF, and PNG.

## See also

[`tinytable-package`](https://vincentarelbundock.github.io/tinytable/man/tinytable-package.html)

## Examples

``` r
if (requireNamespace("tinytable")) {

  tab <-  tabular( (Species + 1) ~ (n=1) + Format(digits=2)*
          (Sepal.Length + Sepal.Width)*(mean + sd), data=iris )
  tab <- toTinytable(tab, theme = "striped")
  tab <- tinytable::style_tt(tab, i = 1:2, background = "teal", color = "white")
  tab

}

    
      // The table is complete without scripts. Only adapt rules to live theme changes.
      if (window.TinyTableRules) {
        window.TinyTableRules.tables.add("tinytable_64xuprlnpew52u11iayr");
        window.addEventListener("load", window.TinyTableRules.watch, { once: true });
      }
    

    #tinytable_64xuprlnpew52u11iayr td.tinytable_css_1, #tinytable_64xuprlnpew52u11iayr th.tinytable_css_1 {  position: relative; --border-bottom: 1; --border-left: 0; --border-right: 0; --border-top: 0; --line-color-bottom: var(--tt-line-color); --line-color-left: var(--tt-line-color); --line-color-right: var(--tt-line-color); --line-color-top: var(--tt-line-color); --line-width-bottom: 0.03em; --line-width-left: 0.1em; --line-width-right: 0.1em; --line-width-top: 0.1em; --line-type-bottom: solid; --line-type-left: solid; --line-type-right: solid; --line-type-top: solid; --trim-bottom-left: 0%; --trim-bottom-right: 0%; --trim-left-bottom: 0%; --trim-left-top: 0%; --trim-right-bottom: 0%; --trim-right-top: 0%; --trim-top-left: 0%; --trim-top-right: 0%; ; text-align: center }
    #tinytable_64xuprlnpew52u11iayr td.tinytable_css_2, #tinytable_64xuprlnpew52u11iayr th.tinytable_css_2 {  position: relative; --border-bottom: 1; --border-left: 0; --border-right: 0; --border-top: 0; --line-color-bottom: var(--tt-line-color); --line-color-left: var(--tt-line-color); --line-color-right: var(--tt-line-color); --line-color-top: var(--tt-line-color); --line-width-bottom: 0.03em; --line-width-left: 0.1em; --line-width-right: 0.1em; --line-width-top: 0.1em; --line-type-bottom: solid; --line-type-left: solid; --line-type-right: solid; --line-type-top: solid; --trim-bottom-left: 0%; --trim-bottom-right: 3%; --trim-left-bottom: 0%; --trim-left-top: 0%; --trim-right-bottom: 0%; --trim-right-top: 0%; --trim-top-left: 0%; --trim-top-right: 0%; ; text-align: center }
    #tinytable_64xuprlnpew52u11iayr td.tinytable_css_3, #tinytable_64xuprlnpew52u11iayr th.tinytable_css_3 {  position: relative; --border-bottom: 1; --border-left: 0; --border-right: 0; --border-top: 0; --line-color-bottom: var(--tt-line-color); --line-color-left: var(--tt-line-color); --line-color-right: var(--tt-line-color); --line-color-top: var(--tt-line-color); --line-width-bottom: 0.03em; --line-width-left: 0.1em; --line-width-right: 0.1em; --line-width-top: 0.1em; --line-type-bottom: solid; --line-type-left: solid; --line-type-right: solid; --line-type-top: solid; --trim-bottom-left: 3%; --trim-bottom-right: 0%; --trim-left-bottom: 0%; --trim-left-top: 0%; --trim-right-bottom: 0%; --trim-right-top: 0%; --trim-top-left: 0%; --trim-top-right: 0%; ; text-align: center }
    #tinytable_64xuprlnpew52u11iayr td.tt-s4, #tinytable_64xuprlnpew52u11iayr th.tt-s4 { position: relative; background-color: var(--tt-striped-bg, rgba(128, 128, 128, .14)) }
    #tinytable_64xuprlnpew52u11iayr td.tt-s5, #tinytable_64xuprlnpew52u11iayr th.tt-s5 { position: relative; color: white; background-color: #008080; --tt-line-color: var(--tt-print-line, white) }
    #tinytable_64xuprlnpew52u11iayr td.tt-s6, #tinytable_64xuprlnpew52u11iayr th.tt-s6 { position: relative; text-align: center }
    

      


 
```

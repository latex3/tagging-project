---
title: "Tagging of Heading Structures in LaTeX"
---

<script src="https://texlive.net/cm6-test/cm6.bundle.min.js"></script>
<script src="https://texlive.net/runlatex3-cm6.js"></script>
<script>
function generatepreamble(t,e) {return e.getValue();}
      runlatex.overleafURI=null;

      runlatex.texts ={
	  "Open in Overleaf": "",
	  "TeXLive.net":      "Generate Tagged PDF",
	  "Delete Output":    "Delete Output",
	  "Compiling PDF":    "Compiling Tagged PDF",
          "Added Code":       "",
	  "End Added Code":   "",
	  "Top Caption":      "",
	  "metadata":         ""
      }

runlatex.editorlines=20;

</script>

# Tagging Heading Structures

<div style="float:right; width: 8em; padding:1em;border:solid thin black; background-color:#EFEFEF" markdown=1>

  [Generic headings](#1-generic-heading-template-implementation)

  [Packages](#2-package-reimplementationsadjustments)

  [KOMA](#3-koma-script-classes)

  [Memoir](#4-memoir-class)

</div>

<div style="margin:1em;padding:1em;border:solid thin black;" markdown=1>

Current work on the LaTeX Tagging project is centered around providing
a framework for declaring accessible section heading structures via
_LaTeX Templates_. This will form the basis for providing updates
to existing document classes, either directly or via emulations of
existing packages such as titlesec.

This page allows selected LaTeX tagging examples to be processed with
LaTeX to produce PDF which may then be viewed or validated to
the [PDF/UA-2](https://pdfa.org/iso-14289-2-pdfua-2/)
accessibility standard.

Validation is provided by the open source
[veraPDF](https://verapdf.org/) validator hosted at
[texlive.net](https://texlive.net) and by the LaTeX project
[show-pdf-tags](https://texlive.net/showtags) validation hosted on the
same server.  As a convenience, a link is provided to open the
generated PDF at [ngPDF](https://ngpdf.com). ngPDF is provided free of
charge by its authors, although is not open source, it is not a
necessary component of the validation services shown on this page.

The [tagging status
page](https://latex3.github.io/tagging-project/tagging-status) lists
many test files showing the tagging status of over a thousand LaTeX
packages. A small sample are highlighted here, corresponding to
current work items.

The examples are presented in an online editor to allow you to
experiment and change the examples. The resulting TeX files are _not_
stored and all generated PDF are deleted from the server after an
hour. The current public release of `lualatex-dev` from
[TeXLive](https://www.tug.org/texlive/) is used to process all
examples. Development code from the LaTeX git repositories is _not_
used here.

---

We are grateful that a part of this project
is funded through [NGI0 Commons Fund](https://nlnet.nl/commonsfund), a fund established by [NLnet](https://nlnet.nl) with financial support from the European Commission's [Next Generation Internet](https://ngi.eu) program. Learn more at the [NLnet project page](https://nlnet.nl/project/LaTeX-Ecosystem-A11y).

[<img src="https://nlnet.nl/logo/banner.png" alt="NLnet foundation logo" width="20%" />](https://nlnet.nl)
[<img src="https://nlnet.nl/image/logos/NGI0_tag.svg" alt="NGI Zero Logo" width="20%" />](https://nlnet.nl/commonsfund)

</div>


## 1. Generic Heading Template Implementation

The standard `article` class will already use the heading templates as
shown in the example below.  This is included here to demonstrate this
test infrastructure, before the emulation of the heading packages has
been undertaken.

```latex
{% include_relative article-01.tex %}
```

### 1a. Implement generic order key handling

In layouts for headings, captions, etc. the placement of individual
data items (such as fixed strings like "Chapter", a generated number,
the title, an optional sub-title, some punctuation, etc.) needs a
flexible solution in templates. This avoids the need for different
templates just because the order of title and number got swapped or
because of similar minor differences.

To allow for such variations within a single template, the concept of
"order" keys has been developed. The template support code was
augmented to offer a `\template_process_order_clist:nnn` command that
takes an order key defined by the template and processes its comma
list to typeset the items (and generate appropriate tagging for them).
You may find the documentation in [latex-lab on
CTAN](https://ctan.org/tex-archive/macros/latex-dev/required/latex-lab)
or on your LaTeX installation with `texdoc latex-lab-template`.

The test file below defines a small template (that is not doing much)
but lets you experiment with the mechanism and its results.


```latex
{% include_relative 1a-order-key-01.tex %}
```

The new mechanism has also been applied in the templates used to
declare theorem-like environments.  In the next example various
changes are made to the plain instance of type theoremstyle to exhibit
some of the features:

```latex
{% include_relative 1a-order-key-theorem.tex %}
```

We have also replaced the initial templates for heading commands to
make full use of the order key functionality. This is explored in the
next example:


```latex
{% include_relative 1a-order-key-headings.tex %}
```



### 1b. Implement layout styles

Not yet done.




### 1c. Interface to page styles

Not yet done.




### 1d. Implement layouts based on verso/recto pages and numbered/unnumbered

In some document designs, different layouts for headings are used depending on the page they are placed on. For example, the heading text always extends into the outer margin, i.e., to the right on recto (odd) pages and to the left on verso pages. The design of headings without a number is also fairly often quite different from that for headings with a number.

Capturing such variations in every heading template is possible but fairly complicated and inefficient. For that reason we offer a different interface (similar to that for document “contexts”). If the heading template instance for the heading command is `⟨name⟩` then

- `⟨name⟩:recto` if defined is the instance name for recto (odd) pages;
- `⟨name⟩:verso` is the instance name for verso pages;
- `⟨name⟩:⟨recto-or-verso-or-empty⟩:unnumbered` is the instance name for unnumbered headings on recto, verso, or all pages.

If some of these instances are defined then the most specific one matching the current context is used, e.g., a `\section*` command on an odd page will try to use `section:recto:unnumbered` or `section::unnumbered` or `section:recto` or `section` in that order.

The example below sets up such instances and lets you experiment with them:

```latex
{% include_relative 1d-conditional-templates-01.tex %}
```



### 1e. Extend key binding setup

In some templates the variable names in the key binds need to contain
characters normally not directly usable, e.g., a number or a
hyphen. To support this the template declaration syntax was extended
with the keyword `name` so that one can write
```
 separator-a = name {l__trial_separator-a_tl}
```
which generates `\__trial_separator-a_tl` a macro name that can't be
written directly because of the hyphen, which is normally not allowed
in macro names (the same would be the case if you need a digit as part of
the name). This is, for example, needed in the order processing
implementation where such variables are constructed from key names
that may contain such characters.

As an example testing the implementation for the new keyword look at
the test in section [1a](#1a-implement-generic-order-key-handling)
which makes use of the functionality in 3 places.





## 2. Package Reimplementations/adjustments


### 2a-2e. titlesec

The [titlesec](https://ctan.org/pkg/titlesec) package is incompatible
with the LaTeX tagging code. As it is used in many document classes we
reimplement its user interface using the new template approach for
headings. This emulation is under way and the current section tracks
the parts that are already emulated.


### 2a. Emulate titlesec's `\titleformat`

The `\titleformat` declaration is one of the two main interfaces
offered by the package to adjust the heading layout. It is now fully
emulated as shown in the examples below. Some "layout styles" (in the
optional argument) are not yet available as these are developed as
part of 1b above. If such a style is used, e.g., `frame`, it will be
automatically replaced by `block`. This limitation will be automatically
lifted with the completion of 1b.

```latex`
{% include_relative 2a-titlesec-01.tex %}
```

The `\titleformat` declaration can also be used with a `*` in which
case it only takes 2 arguments. This form is meant for simpler layout
adjustments as shown in the next example.

```latex`
{% include_relative 2a-titlesec-02.tex %}
```


### 2b. Emulate titlesec's `\titlespacing`

Not yet done.


### 2c. Emulate titlesec's package options

The titlesec package offers a number of options that allows simple
customizations of all document headings. These include setting font
attributes, placing the headings flushleft/right or center,
uppercasing all headings and a few others. The test document below
shows the main options.

```latex`
{% include_relative 2c-titlesec-options-01.tex %}
```

Another example using the article class and some other options by default:

```latex`
{% include_relative 2c-titlesec-options-02.tex %}
```

There are a few more options, e.g., those related to page styles. These
are currently accepted but not acted upon, because they all need
additional support in the heading templates (which is provided by a
different milestone in the project).


### 2d. Emulate titlesec's `\titleline` and `\titlerule`

Not yet done.


### 2e. Emulate titlesec's `\titleclass`

Not yet done.


### 2f. The `fncychap` package

The [fncychap](https://ctan.org/pkg/fncychap) package implements a
number of chapter layouts and offers customization possibilities to
adjusts these layouts.  Originally written about 20 years ago, its
implementation directly alters several LaTeX's internals to provide the
customization possibilities and as a result its code is incompatible
with LaTeX's new heading code that enables tagging.

We have now provided adjustments to the package code that are
automatically loaded when the package is used in a document. With
these adjustments all chapter layouts offered by the package become
tagging-aware and the package can thus be used when producing
accessible documents.

The following example document loads the package and then shows the
the results of all chapter layouts one after another (the somewhat
lengthy code at the top of the example is only there to allow more
than one chapter layout to be used in a single document. A normal
usage of the package would just have a line like
`\usepackage[Lenny][fncychap]` in the preamble).

```latex
{% include_relative 2f-fncychap-01.tex %}
```

In this second example a customized design is exhibited showing that
freeform customizations as offered by the package work as well and
result in tagged and accessible chapter headings.

```latex
{% include_relative 2f-fncychap-02.tex %}
```



### 2g. The `quotechap`package



### 2h. The `tocloft` package

The [tocloft](https://ctan.org/pkg/tocloft) package was incompatible
with the LaTeX tagging code and this example demonstrated one of the
issues with it: the TOC data is incomplete and not correctly tagged.
This is no longer the case: the package was updated and is now
compatible with LaTeX's tagging functionality.


```latex
{% include_relative 2h-tocloft-01.tex %}
```


## 3. KOMA-Script Classes


## 4. memoir Class

## 6.  Additional `memoir` class integration tasks

### 6b.  Implement general `+= `key syntax

We have extended the parser for both templates and general keyvals (`l3keys`) to
allow the syntax `<key> += <value>` to be used to extend or add to an existing
key value, where that is appropriate for the key type. For example, if the key
stores a length, then
```latex
key-one  = 10pt,
...
key-one += 5pt
```
would result in the underlying variable holding a value of 15 pt. Similarly,
for a key taking a series of tokens
```latex
key-two  = abc,
...
key-two += def
```
would lead to a sorted value of `abcdef`.

A full demonstration is shown in the demonstration file:
```latex
{% include_relative 6a-key-adjustment.tex %}
```

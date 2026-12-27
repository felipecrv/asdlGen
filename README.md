# asdlGen

This is a Git import of the historical **asdlGen** CVS repository. The
imported history runs from December 1997 to commit `9e9d31b` on February 7,
2002. At that commit, [`configure.in`](asdlGen/configure.in) identifies the generator
as `2.0-beta`. The original
[Zephyr ASDL home page](https://asdl.sourceforge.net/) describes the project
and links to its [SourceForge archive](https://sourceforge.net/projects/asdl/).

The Zephyr project developed the Abstract Syntax Description Language (ASDL)
so that compiler components written in different languages could exchange
syntax trees and other intermediate representations. From a single ASDL
description, `asdlGen` generates data types and functions to read and write
trees in a portable binary format called a *pickle*.

## Exploring the source

Start with [`slp.asdl`](asdlGen/src/asdl/tests/slp.asdl), a small language for
straight-line programs. Its expression type has three alternatives.

```asdl
exp = Id(identifier)
    | Num(int)
    | Op(exp,binop,exp)
```

An expression is a variable, an integer, or a binary operation whose operands
are themselves expressions. ASDL even describes its own parser's output in
[`asdl.asdl`](asdlGen/src/asdl/asdl.asdl).

The [Standard ML implementation](asdlGen/src/sml) generates code for C, C++, Java,
Standard ML, OCaml, Haskell, and Icon. The [driver registry](asdlGen/src/sml/main/export.sml)
also lists outputs for HTML documentation, XML DTDs, and Yacc grammars.

For an example of two languages exchanging a tree, follow the
[C++ gateway](zsuif_gateway/zsuif_gateway_pass.cpp) as it writes a SUIF
compiler representation using the [ZSUIF schema](zsuif_gateway/zsuif.asdl).
The [Standard ML expander](zsuif_expander/main.sml) reads the binary
`.zsuif` file and writes a text file with the extension `.dec`.

The original [release notes](asdlGen/README.sgml), [installation instructions](asdlGen/INSTALL.sgml),
and [change log](asdlGen/CHANGES.sgml) document the tool and its build environment
at the time. See [COPYRIGHT](asdlGen/COPYRIGHT) for the original license terms.

## Academic references

- Daniel C. Wang, Andrew W. Appel, Jeff L. Korn, and Christopher S. Serra.
  [The Zephyr Abstract Syntax Description Language](https://www.usenix.org/legacy/publications/library/proceedings/dsl97/full_papers/wang/wang_html/wang.html).
  *Proceedings of the USENIX Conference on Domain-Specific Languages*,
  1997, pp. 213–228. Introduces ASDL and explains how the generator maps
  types to different languages and encodes trees as pickles.
- David R. Hanson. [Early Experience with ASDL in lcc](https://arxiv.org/abs/cs/9810013).
  1998, arXiv:cs/9810013. Describes how Hanson split the `lcc` C compiler
  into two components that exchange trees defined in ASDL.

# Bookstore XML Validation

An XML document describing a bookstore catalogue, with a Document Type Definition (DTD) and an XML Schema (XSD) that validate its structure and data types.

## Features

- `bookstore.xml`: sample catalogue of books with ISBN, title, author, price and category.
- `bookstore.dtd`: structural rules, including a required `isbn` attribute.
- `bookstore.xsd`: stricter validation with data types, such as a decimal price.

## Technology

XML, DTD, XML Schema (XSD)

## Prerequisites

Any XML validator, for example `xmllint` or an IDE with XML support

## Getting started

Validate against the DTD and the schema:

```bash
xmllint --noout --valid bookstore.xml
xmllint --noout --schema bookstore.xsd bookstore.xml
```

## Project structure

| Path | Description |
|---|---|
| `bookstore.xml` | Bookstore catalogue |
| `bookstore.dtd` | Document Type Definition |
| `bookstore.xsd` | XML Schema |

## Context

Experiment 6 of the web technologies laboratory course.

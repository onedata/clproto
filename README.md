clproto
=======

*clproto* is a part of *onedata* system that unifies access to files stored at heterogeneous data storage systems 
that belong to geographically distributed organizations.

Goals
-----

The goal of *clproto* is to provide a communication contract between *oneprovider* (self-scalable cluster that
will is a central point of each data centre that uses *onedata*) and *oneclient* (a user space file system that that
frees users from problems related to data access in heterogeneous environments).

Getting Started
---------------

*clproto* is **not** a standalone project. It shouldn't be built separately. It should be build only with 
*oneprovider* or *oneclient*.

Errors in `Status`
------------------

A `Status` with a `code` other than `ok` carries the error in `description`,
as JSON:

```json
{
    "id": "posix",
    "details": {"errno": "enoent"},
    "description": "Operation failed with POSIX error: enoent.",
    "ctx": null
}
```

Oneprovider sets it in every such `Status` that it sends: the error that
failed the request or, when it has only the code, the POSIX error of that
code. The `id` names an error of the Onedata errors catalog, `details` hold
that error's own fields, and `ctx` says where the error was created, or is
`null`.

Act on `code`, and read `description` for what exactly went wrong: the errno
of the error may differ from `code`. A request of OneS3 about a space that the
provider doesn't support, for one, ends with `enxio` and the
`spaceNotSupportedBy` error.

Support
-------
For more information visit project *Confluence* or write to <wrzeszcz@agh.edu.pl>.
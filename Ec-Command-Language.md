# Ec Command Language

Currently Ec has Two command

- Find
- Edit

## Find

It works same as Acme's Look command.

e.g

```
Find Hello world
```

Will search string "Hello world", and jump mouse cursor to it.

## Edit

Edit command language is little modification of:

[The Sam Command Language](http://doc.cat-v.org/bell_labs/sam_lang_tutorial/)

It modified some syntax:

- Redirect command `>`, `<`, `|`, use `/` to specify command:

`</date/`, `>/wc/`, `|/gofmt/`
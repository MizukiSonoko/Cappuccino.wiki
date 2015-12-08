#API Basic

## Cappuccino(int argc, char *argv[])
Setup Cappuccino.  
Read option and initialize.  
**Insert an argument of main simply**
```C++
int main(int argc, char *argv[]) {
	Cappuccino::Cappuccino(argc, argv);
    ...
```

## document_root(const string& path)
Set document root.  
default document root is "".
```C++
int main(int argc, char *argv[]) {
    ...
    Cappuccino::document_root("html");
    ...
```
and
```sh
$ tree  .
.
├── html
│   └── index.html
├── Makefile
├── sample
└── sample.cpp
```
We can read file html/index.html

## static_directory(const string& directory_name)
Set static root. same as above  
default static root is "public".
```C++
int main(int argc, char *argv[]) {
    ...
    Cappuccino::static_directory("public");
    ...
```
and
```sh
$ tree  .
.
├── public
│   └── sample.css
├── Makefile
├── sample
└── sample.cpp
```
We can read file public/sample.html


# Technical documentation

[xcore-pre-release.20230821.pdf](https://github.com/VDVde/OJP/files/12395041/xcore-pre-release.20230821.pdf)


# Where to find the generated HTML tables

TODO

# How to import into MS Word

Description of the steps:

## 1. Prepare HTML document:

Process the file by an appropriate "HTML minifier" program to remove line breaks and blanks between tags (otherwise unwanted blanks may appear in the tables when imported into Word).

Online HTML minifier: [https://jsonformatter.org/minify-html](https://jsonformatter.org/minify-html)

An (untested) alternative may be the program from [https://github.com/kangax/html-minifier](https://github.com/kangax/html-minifier) with parameter `--collapse-whitespace`


## 2. In an empty Word document:

2.1 Read / import the HTML file into Word (via Insert - Text - Object - Text from file)

Alternative: Right-click the HTML file and open it with Word.

2.2 Change text format for the complete content to Cambria, 8 pt

2.3 Change paragraph settings for the complete content as follows:

![grafik](https://github.com/VDVde/OJP/assets/82838870/1f69b16a-e627-48a6-9a84-6c57485549e1)

2.4 For each table, apply template "normal":
![grafik](https://github.com/VDVde/OJP/assets/82838870/46503e95-b5c6-46f2-8a78-87beeab4fd57)

## 3. In the specification document:

3.1 In the first column of the copied tables, remove any hyperlinks (they point to groups - for which there are no separate documentation tables)

3.2 For each new section added for a table, mark the name in the section title as a referencable / linkable token:
![grafik](https://github.com/VDVde/OJP/assets/82838870/2fff8325-009f-4529-b53d-c00ee881fc92)
![grafik](https://github.com/VDVde/OJP/assets/82838870/b353759f-a78e-4fed-a714-0ee1bdb520ba)



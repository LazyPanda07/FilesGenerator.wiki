**Each settings file needs to set generation mode.**

## General

* generationMode - Available modes: CPP, Custom.
* script - `Script` text that runs in format - `Script` {absolute path to created file}
* pathToScript - Path to file that has script and runs in format `Path to script file` {absolute path to created file}

## CPP mode

* headerSamplePath - path to text file with sample to create header file
* headerOutPath - output path for created header file
* headerSampleArguments - arguments for placeholders in format - {0}, {1}, ..., all arguments must be array of strings

***

* cppSamplePath - path to text file with sample to create .cpp file
* cppOutPath - output path for created .cpp file
* cppSampleArguments - arguments for placeholders in format - {0}, {1}, ..., all arguments must be array of strings

## Custom mode

* customSamplePath - path to text file with sample to create custom file
* customOutputPath - output path for created custom file
* customSampleArguments - arguments for placeholders in format - {0}, {1}, ..., all arguments must be array of strings

# Example
``` json
{
  "generationMode": "CPP",

  "headerSamplePath": "header.txt",
  "headerOutPath": "src/output",
  "headerSampleArguments": [
    "NewClass"
  ],

  "cppSamplePath": "cpp.txt",
  "cppOutPath": "src/output",
  "cppSampleArguments": [
    "NewClass"
  ]
}
```
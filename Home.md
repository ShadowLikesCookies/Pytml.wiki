# HTML Elements Creation and Management


## Introduction



This package provides a set of functions to create, manage, and incrementally update HTML elements.

It includes functions for creating div, h1, and p elements with custom attributes such as class, id, lang, style, and title. 

The package also includes functionality to read, increment, and write data to JSON files for tracking class and id values.
## Functions:

# div_element(Text=None, Class=None, ID=None, Lang='EN', Style='', Title='', Is_Internal=False)

Creates a div element with the specified attributes and text content. If Is_Internal is set to True, the div element will not be written to the file.
## Parameters
### ### ###  Text: str, optional. The text content of the div element.
### ### ###  Class: str, optional. The class attribute of the div element.
### ### ###  ID: str, optional. The id attribute of the div element.
### ### ###  Lang: str, optional. The lang attribute of the div element.
### ### ###  Style: str, optional. The style attribute of the div element.
### ### ###  Title: str, optional. The title attribute of the div element.
### ### ###  Is_Internal: bool, optional. If True, the div element will not be written to the file.
Returns
A string containing the div element with the specified attributes and text content.
h1_element(Text=None, Class=None, ID=None, Lang='EN', Style='', Title='', Is_Internal=False)
Creates an h1 element with the specified attributes and text content. If Is_Internal is set to True, the h1 element will not be written to the file.
Parameters
Text: str, optional. The text content of the h1 element.
Class: str, optional. The class attribute of the h1 element.
ID: str, optional. The id attribute of the h1 element.
Lang: str, optional. The lang attribute of the h1 element.
Style: str, optional. The style attribute of the h1 element.
Title: str, optional. The title attribute of the h1 element.
Is_Internal: bool, optional. If True, the h1 element will not be written to the file.
Returns
A string containing the h1 element with the specified attributes and text content.
p_element(Text=None, Class=None, ID=None, Lang='EN', Style='', Title='', Is_Internal=False)
Creates a p element with the specified attributes and text content. If Is_Internal is set to True, the p element will not be written to the file.
Parameters
Text: str, optional. The text content of the p element.
Class: str, optional. The class attribute of the p element.
ID: str, optional. The id attribute of the p element.
Lang: str, optional. The lang attribute of the p element.
Style: str, optional. The style attribute of the p element.
Title: str, optional. The title attribute of the p element.
Is_Internal: bool, optional. If True, the p element will not be written to the file.
Returns
A string containing the p element with the specified attributes and text content.
read_increment_write(FileName, Directory, class_value=0, id_value=0)
Reads the JSON file, increments the class or id value, and writes the updated value back to the JSON file.
Parameters
FileName: str. The name of the JSON file.
Directory: str. The directory of the JSON file.
class_value: int, optional. The initial class value.
id_value: int, optional. The initial id value.
Returns
The incremented class or id value.
write_to_file(content, filename='index.html')
Writes the content to the specified file.
Parameters
content: str. The content to be written to the file.
filename: str, optional. The name of the file.
create_element(tag, Text='', Class='', ID='', Lang='EN', Style='', Title='', Is_Internal=False)
Creates an HTML element with the specified attributes and text content.
Parameters
tag: str. The HTML tag of the element.
Text: str, optional. The text content of the element.
Class: str, optional. The class attribute of the element.
ID: str, optional. The id attribute of the element.
Lang: str, optional. The lang attribute of the element.
Style: str, optional. The style attribute of the element.
Title: str, optional. The title attribute of the element.
Is_Internal: bool, optional. If True, the element will not be written to the file.
Returns
A string containing the HTML element with the specified attributes and text content.
Usage
To use the provided functions, import them and call them as needed:
python
from html_elements import *
from v2.html_elements import *

a = div_element(Text=h1_element(Text=p_element(Is_Internal=True), Is_Internal=True))

This will create a complex HTML structure using div, h1, and p elements with custom attributes and text content. This organized documentation provides a clear overview of the functions, their parameters, and usage instructions for creating and managing HTML elements effectively.
#code style guidelines
These are the code conventions to strive for in the project. Any project member can contribute to these rules whenever new standards or policies are created.
<br>

## Css style guide
All css class names are written with dashes. <br>
>example: <br>
>`.css-class-name` <br>

Id attributes are to be avoided if possible.
<br>
<br>
Try to organize the attributes in alphabetical order to keep the structure neat. <br>
If Stylus mixins are used these should be declared first. <br>
Try to organize the classes in a logical chronoligical order (in the order they appear in the code).<br>

>example: <br>
>`.css-class-name`<br>
>&nbsp;&nbsp;&nbsp;&nbsp;`span(1/3)`<br>
>&nbsp;&nbsp;&nbsp;&nbsp;`margin `&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`      0px`<br>
>&nbsp;&nbsp;&nbsp;&nbsp;`max-width `&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`   100%`<br>
>&nbsp;&nbsp;&nbsp;&nbsp;`opacity `&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`     0.5`<br>

If attributes has a value of zero, write unit anyway, e.g. 0px, 0%, 0pt etc.<br>
<br>
Always strive to be as general as possible and explain where and what the class is used for if not obvious.

## Javascript style guide
All class names (if any) are written with upper camelcase. <br>
>example: <br>
>`var MyClass;` <br>
<br>

All variable names are written with lower camelcase. <br>
>example: <br>
>`var myVariable;` <br>

Even though javascript does not require semi-colons at end of line we use them as a convention, and easier code reading.<br>
<br>
Strings are written with single quotation marks, unless you write JSON.<br>

>example: <br>
>`var myString = 'this is a string';` <br>

Functions/if-else/for/while statements are written with opening brackets on the same line.<br>
>example: <br>
>`if(william === 'cool'){ `<br>&nbsp;&nbsp;&nbsp;&nbsp;`console.log('Code may have a bug?'); `<br>`
};` <br>

We use `===` and `!==` for comparisons.

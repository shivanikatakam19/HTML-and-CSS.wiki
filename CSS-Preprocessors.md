CSS preprocessors are tools that extend the capabilities of CSS by allowing developers to write more maintainable, flexible, and reusable stylesheets. They add features to the plain CSS such as variables, nesting, mixins, functions, and inheritance.
These preprocessors compile into standard CSS, which browsers can then interpret.   

* [Sass(Syntactically Awesome Stylesheets)](https://www.w3schools.com/sass/sass_intro.php)   
* [LESS(Learner Style styles)](https://www.w3schools.io/css/less-tutorials/)
* [Stylus](https://stylus-lang.com/docs/executable.html)


### Sass (Syntactically Awesome Stylesheets):

* Sass stands for Syntactically Awesome Stylesheet. It is an extension and pre-processor of CSS.   
* Sass reduces the repetition of CSS and therefore saves time.
* When style sheets are getting complex we can use Sass.

Sass Variables:

![image](https://github.com/user-attachments/assets/0d499f0b-3d23-42b3-bcd2-248f5d2c2259)

* So, when using Sass, and the primary color changes, you only need to change it in one place.
* Sass files have the ".scss" file extension.

Sass Nesting:

![image](https://github.com/user-attachments/assets/2e15661c-bd5f-4b96-838d-af7790c31a73)
 
Complies to CSS as:

![image](https://github.com/user-attachments/assets/3cac8562-8fe4-42a8-90a3-2c7bf6b85087)

SCSS Imports:

![image](https://github.com/user-attachments/assets/16878647-137d-4ba7-885b-ddbc7f90cf5f)

@mixin and @include:

![image](https://github.com/user-attachments/assets/d0f7eed8-1c36-4b9d-b947-429836764a42)

@extend:

![image](https://github.com/user-attachments/assets/09963b6f-19de-4497-940c-6e85cfcc61b5)

### LESS(Learner Style styles):

* LESS is an abbreviated Learner Style style and an open-source CSS preprocessor language. The preprocessor writes code using a superset of CSS features, compiling this code to native CSS, and the browser understands CSS styles.
* Provide Arithmetic operators and Basic programming languages with reusable CSS snippets.
* Maintenance is easy as a group of similar styles is placed in a single file.
* File extension is ".less".

Variables in LESS:

![image](https://github.com/user-attachments/assets/dc9cfdad-ee24-467f-9658-65674ea43984)

Nesting in LESS:

![image](https://github.com/user-attachments/assets/76942179-6156-4f8e-871f-d96a0f4c7c6e)

Compiles to CSS as:

![image](https://github.com/user-attachments/assets/dcbfcd11-e716-40e8-b592-4eab68051317)

LESS Import:

![image](https://github.com/user-attachments/assets/b7367e09-d80e-4f6f-8cd3-647d2b1f341e)

LESS mixins:

![image](https://github.com/user-attachments/assets/edc929fb-b580-4f3f-a3a9-534f645a1f02)

Complies to CSS as:

![image](https://github.com/user-attachments/assets/b8cb7558-22b7-48a4-824c-d44ed4fcf0f7)

LESS &: extend

![image](https://github.com/user-attachments/assets/ace05a3b-e88b-4a2f-96ec-50db189bc5e3)

Diff between Sass and LESS:

![image](https://github.com/user-attachments/assets/5b23ca6d-81f1-4e27-b2f3-279a77b7f86f)

### Stylus

* Stylus is a dynamic stylesheet preprocessor language that is compiled into Cascading Style Sheets (CSS). Sass and Less influence its design.
* Flexible; allows for minimal syntax (no braces, semicolons, etc.) or more CSS-like syntax.
* File extension is ".styl".

Variables in Stylus:

![image](https://github.com/user-attachments/assets/f394676c-9ccf-4e5f-9b32-8afb5cef4636)

Nesting:

![image](https://github.com/user-attachments/assets/d4131cd9-a7d9-49c7-9dad-27b9427b954f)

Import:

* When using @import without the .css extension, it's assumed to be a Stylus sheet (e.g., @import "mixins/border-radius").
![image](https://github.com/user-attachments/assets/2e789f01-f222-4241-becc-3e8c2cace278)

Mixins:

![image](https://github.com/user-attachments/assets/d5278f34-0cf5-4428-b932-5e9f4c0852fc)

Extend:

![image](https://github.com/user-attachments/assets/a9717146-512d-4810-843a-ae4f7fa8d07c)
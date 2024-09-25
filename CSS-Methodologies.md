Below are the CSS Methodologies:

* Object-Oriented CSS (OOCSS)
* Block, Element, Modifier (BEM)
* Scalable and Modular Architecture for CSS (SMACSS)
* ITCSS (Inverted Triangle CSS)
* ACSS (Atomic CSS)
* CUBE CSS (Composition, Utility, Block, Exception)

### Object-Oriented CSS (OOCSS):

One goal of the OOCSS methodology is to reduce duplication of the same properties throughout your various style rules.

OOCSS Example
For example, the style of your button elements might be set via two classes that you have given the class of:

.button — provides the button’s basic structure.  
.grey-btn — applies colors and other visual properties

.button {   
   box-sizing:border-box;   
   height: 50px;   
   width: 100%;  
}   
.grey-btn {   
background: #EEE;   
border:1px solid #DDD;   
box-shadow: rgba(0, 0, 0, 0.5) 1px 1px 3px;   
color: #555;   
}   

Descendant selectors are discouraged in OOCSS .wrapper .blog-post .button { ... }   
We can use `:first-child` instead of these hierarchy classes.

### Block, Element, Modifier (BEM):

**Block:**   
* A functionally independent page component that can be reused. In HTML, blocks are represented by the class attribute.   
* The block name should describe its purpose, not its nature. (ex: class = "error" not class ="big-text")   
* The block shouldn't influence its environment, meaning you shouldn't set its external geometry (margin) or positioning.   
* You also shouldn't use CSS tags or ID selectors when using BEM. 
  
![image](https://github.com/user-attachments/assets/5c1d63ef-036c-470c-89d9-60c040720618)

### Nesting:   

Blocks can be nested in each other.

You can have any number of nesting levels.

Example:   

![image](https://github.com/user-attachments/assets/62073af6-9f8f-4afc-a2ff-be35f1b4f9e0)

### Element:

* A composite part of a block that can't be used separately from it.   
* The [element name](https://en.bem.info/methodology/naming-convention/#element-name) describes its purpose ("What is this?" — item, text, etc.), not state ("What type, or what does it look like?" — red, big, etc.).
* The structure of an element's full name is block-name__element-name. The element name is separated from the block name with a double underscore (__).

![image](https://github.com/user-attachments/assets/8a361ce6-23d1-454b-bc34-1d64a6288e52)

### Modifier:

* An entity that defines a block or element's appearance, state, or behavior.
* The [modifier name](https://en.bem.info/methodology/naming-convention/#block-modifier-name) describes its appearance ("What size?" or "Which theme?" and so on — size_s or theme_islands), its state ("How is it different from the others?" — disabled, focused, etc.) and its behavior ("How does it behave?" or "How does it respond to the user?" — such as directions_left-top).
* The modifier name is separated from the block or element name by a single underscore (_).

![image](https://github.com/user-attachments/assets/db92c7eb-4dbf-47a7-b937-6f19a52d798e)

![image](https://github.com/user-attachments/assets/175c855e-89cf-4482-9c60-262a3312fb00)

* A Modifier can't be used alone

### Scalable and Modular Architecture for CSS (SMACSS):

![image](https://github.com/user-attachments/assets/1e62151e-a6c1-4bec-b145-db077be17256)

* SMACSS discourages the use of descendant selectors.   

Example:

![image](https://github.com/user-attachments/assets/68f52dfc-faf4-4e0e-b48b-34f947426279)

### ITCSS (Inverted Triangle CSS):

Purpose: A way to structure CSS that focuses on the order of specificity, going from general to specific.

Layers:
1. Settings: Global variables like colors, fonts, etc.
1. Tools: Mixins, functions, and placeholders (Sass).
1. Generic: Resets and normalize styles.
1. Elements: Default element styles (like h1, p, etc.).
1. Objects: Reusable components with no specific location or purpose.
1. Components: Specific UI components (e.g., buttons, cards).
1. Trumps: Utility classes that override other styles (e.g., .hidden, .clearfix).

Example:

![image](https://github.com/user-attachments/assets/41546262-dd70-47f4-8d4b-3e51d5c2f291)

### ACSS (Atomic CSS):
* To use very small, single-purpose classes for styling elements (often called utility-first CSS). This methodology embraces the idea of using many small utility classes instead of larger, component-level styles.

* Principle: Each class does one thing only (e.g., setting margin, padding, text color).

Example:

![image](https://github.com/user-attachments/assets/498cbf56-1275-43e6-a077-46e6f0a8a7a0)

### CUBE CSS (Composition, Utility, Block, Exception):

* Purpose: A methodology that focuses on simplicity, scalability, and maintainability.
* Core ideas:
Composition: Make sure components are composed of different smaller parts.

Utility: Have utility classes for common things like margins, paddings, and layout.

Block: Define blocks/components that encapsulate a single responsibility.

Exception: Apply exceptions or overrides as necessary.

Example:

![image](https://github.com/user-attachments/assets/c44839ff-1284-4079-a588-28152e8b2de5)

By using `<stack-links>` you can give its own [link reference](https://github.com/gigaherz/Guidebook/wiki/2.-Book-XML-structure#links) (it has to be inside the book).

Then, whenever given item appears as [stack](https://github.com/gigaherz/Guidebook/wiki/2.-Book-XML-structure#itemstacks) or part of recipe inside of the book, user can click it and it will take him to the specified section.

Example:
```xml
<stack-links>
  <stack item="minecraft:coal">:recipes</stack>
  <stack item="minecraft:dirt">dynamic:dynamic_username</stack>
</stack-links>
```

`<stack-links>` has to be placed directly before `</book>`.
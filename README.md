# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:

- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf).

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

`indexOf` and `findIndex` both help you find where something is in an array, but they work in different ways.

- **`indexOf`** looks for an exact value. It tells you the position of that value in the array. If it can’t find it, it gives `-1`.

  ```js
  const colors = ["red", "blue", "green"];
  console.log(colors.indexOf("blue")); // 1
  console.log(colors.indexOf("yellow")); // -1
  ```

- **`findIndex`** looks for something using a test or rule you make. It runs a function on each item and tells you the position of the first one that matches your rule.

  ```js
  const numbers = [10, 20, 30, 40];
  const index = numbers.findIndex((num) => num > 25);
  console.log(index); // 2
  ```

**In short:**
Use `indexOf` when you know the exact value you want.
Use `findIndex` when you need to check for something that meets a condition.

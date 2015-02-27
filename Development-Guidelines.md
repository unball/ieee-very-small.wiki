This page contains guidelines that all project members should follow when producing new source code for the UnBall Robot Soccer Team.

Code style is definitely important to make the UnBall Robot Soccer Team software elegant, reusable, easy to understand and to maintain. It is strongly recommended that all code produced in this project follow the  suggestions below whenever applicable.

These guidelines, however, are not immutable and may be changed if the developers agree and have strong reasons to do so. In this case, changes must be documented in this page and applied to all software.

The most important guideline is: **be consistent** and every little thing is gonna be alright.

## Language

All coding, documentation, tutorials, and any other materials should be written in English. This makes the project available to a broader number of people. When necessary, material may be produced in Brazilian Portuguese (e.g. presentations in University of Brasília) with possible English translations.

## Coding style

### Files
* **Source files:** Should have .cpp extension. This is the file where you implement classes and functions.
* **Header files:** Should have .hpp extension. This is the file where you describe classes and prototype functions for the associated .cpp file. Based on these discussions ([1](http://www.cplusplus.com/forum/beginner/5882/), [2](http://stackoverflow.com/questions/152555/h-or-hpp-for-your-class-definitions), and [3](http://stackoverflow.com/questions/5171502/c-vs-cc-vs-cpp-vs-hpp-vs-h-vs-cxx)) and on internal discussions by the development team, we agreed to use .hpp for C++ pure headers and .h for C pure/compatible headers.

### Directories
* **src/:** Source files
* **include/:** Header files
* **include/impl/:** Templated implementation files
* **config/:** Configuration files
* **data/:** Multimedia data, such as images, videos, music etc
* **launch/:** ROS launch files
* **Directory names:** Always lowercase with underscores, such as "vision/kinect_camera.cpp"

### Formating
* **Identation:** Indent 4 spaces at a time and use spaces only.
* **Line Length:** Each line should be at most 120 characters long.
* **Whitespaces:** Avoid unnecessary whitespaces whenever possible. Follow English language conventions for spacing. Do not put space between a function name, its parenthesis, and variables. Do not put trailing spaces to align comments or variables assignments. Example:

```
void f(bool b);
int i = 0;
int x[] = {0}; // Robots positions
```

* **Braces:** Both opening and closing braces go to their own lines in order to keep readability. Example:

```
int main(int argc, char **argv)
{

}
...
if (a < b)
{
    // do stuff
}
```

* **Pointer declaration:** Attach the asterisk to the variable name `int *p` instead of its type `int* p`, since C/C++ parses the pointer only to the first variable, which avoids weird situations such as `int* p1, *p2, *p3, ...`.

* **Passing argument as a parameter:** Attach the reference sign to the variable name, as in `void foo(Robot &robot)`.

* **Header guards:** All header files must start with a `#ifndef` guard in order to avoid prevent multiple inclusion. For example, a file "unball/src/foo/bar.h" must have the guard:

```
#ifndef UNBALL_FOO_BAR_H_
#define UNBALL_FOO_BAR_H_
...
#endif  // UNBALL_FOO_BAR_H_
```

* **Names of includes:** Header files should included using `#include <>`. For example, "include/unball/base/logging.h" should be included as `#include <unball/base/logging.h>`

* **Includes with .cpp**: Whenever a .cpp file has an associated .hpp, all the includes should go to the header file, which is the only include in the .cpp file. Example:

src/foo/bar.cpp
```
#include <unball/foo/bar.hpp>
...
# rest of the code
```

include/unball/foo/bar.hpp
```
#include <string>
#include <iostream>

#include <ros/ros.h>
...
# rest of the code
```

* **Order of includes:** Include from the most general libraries to the most specific ones for readability and to avoid hidden dependencies. Use the following order as a reference: associated header file, C libraries, C++ libraries, ROS libraries, OpenCV libraries, UnBall ROS Messages' headers, other module's headers. Put a blank line between the header category to make it easier to maintain. Example:

```
#include <cmath>
#include <sys/types.h>
#include <unistd.h>

#include <hash_map>
#include <vector>

#include <ros/ros.h>

#include <opencv2/opencv.hpp>

#include <unball/ExampleMessage.h>

#include <unball/base/basictypes.h>
#include <unball/base/commandlineflags.h>
#include <unball/foo/public/bar.h>
```

* **Single-line conditionals and loops:** Braces should be omitted if the block has only one line. However, a if-else that any condition have more than one line must use braces. Do not put an if statement in the same line as `if (x < 0) x = 0;`. Example:

```
if (x < 0)
    x = 0;
...
if (x < 0)
    x = 0;
else if (x > 10)
    x = 10;
...
if (x < 0)
{
    x = 0;
}
else if (x > 10)
{
    x = 10;
    std::cout << x << std::endl;
}
...
for (int i = 0; i < 10; ++i)
    std::cout << i << std::endl;
```

* **Switch-cases:** The cases must have one level of indentation and its procedures another level. Always use break statements in all cases and indent it in two levels as well. Include a default condition (which may print a warning or raise an error, for instance). Example:

```
switch (bar)
{
    case 0:
        ++bar;
        break;
    case 1:
        --bar;
        break;
    default:
        std::cout << "Error: bar case not found." << std::endl;
        break;
}
```

* **Enumerations:** Each part must go in a different line.
```
enum State
{
    Stop,
    Run,
    Pause,
    Return
};
```

* **Classes:** Define the public methods first, then the private attributes. Alls keep methods before variables. Write getters and setters to the attributes when necessary. Use half-indentation for the `public:` and `private:` keywords. Empty methods may be inlined.

```
class MyClass : public OtherClass
{
  public:
    MyClass();
    explicit MyClass(int var);
    ~MyClass() {}

    void SomeFunction();

  private:
    bool SomeInternalFunction();

    int some_var_;
    int some_other_var_;
};
```

### Operators
* **Increment and decrement operators:** Prefer the usage of pre-increment `++i` than post-increment `i++`, since pre-increment is never less efficient than post-increment and usually more efficient. The same principle applies to decrement. Avoid constructions such as `int x = i++;`, preferring splitting into two different operations `int x = i; ++i;`.
* **Ternary operator:** It's permitted to use the ternary operator in case the boolean comparison is simple, such as `int x = (y == 0 and z == 0) ? 1 : 0;`. Never use the ternary operator for complex comparisons.
* **Boolean operators:** Prefer to use the C++ style boolean operators `and`, `or` and `not` than the C style `&&`, `||` and `!`, since it enhances the readability of the code.

### Functions and methods
* **Do one thing only:** Each function and method must do one thing and one thing only, which must be explicit in it's name. Do not be afraid of breaking a function into many others. Do not be afraid of one line functions that simply give a better name for something else.
* **Size:** It is strongly encouraged that a function or method have less than 45 lines.
* **Return:** Do not wrap trivial return values with parentheses, such as `return 0` or `return position`, but do wrap when returning expressions, such as `return (x == 0 and y == 1)`.

### Naming
* **Class:** Should be cased starting with capital letter. Usually, classes names are composed by nouns. Example: `class Robot`
* **Class variables:** Should be lowercase with underscores, including a trailing underscore. Do not use `this->` to reference a class variable. Example: `float wheel_size_`
* **Function and methods:** Should be cased starting with lowercase. All functions and methods perform actions, therefore, their names must explicitly explain what it produces. Start with a verb, such as `get`, `set`, `has`, `is`, `calculate` etc. Example: `float calculateAreaOfCircle(float radius)`
* **Variables:** Should be lowercase with underscores. Example: `int game_state`
* **Constants:** Should be uppercase with underscores. Example: `#define NUM_PLAYERS 6` or `const static int MY_CONSTANT = 1000;`
* **Mnemonic names:** Names should be meaningful and easy to understand. Avoid variable names with only one letter unless it is a iteration counter `i`, `j` or `k`. Avoid abbreviations such as `int n_rqst` instead of `int num_request` unless it is widely used and its meaning is well-known, such as `num`, `msg`, `cpu` etc.

### ROS integration
* **Use rosconsole for output:** Do not use `printf` or `std::cout`. Example: `ROS_INFO("Testing");`

## Comments and documentation
* **Code must be documented:** Undocumented code, however functional it may be, cannot be maintained. Use Doxygen to auto-document our code with rosdoc.
* **Files:** Every file must start with a documentation header following the standard below. .cpp files should explain the implementation details.

```
/**
 * @file   <name of the file>
 * @author <name of the author>
 * @date   <date>
 *
 * @attention Copyright (C) 2014 UnBall Robot Soccer Team
 *
 * @brief <small description of the file purpose>
 *
 * <detailed description which may contain examples and test cases>
 */
```

* **Functions:** Should explain the purpose of the function, its parameters, and the expected return. Example:

```
/**
 * A normal member taking two arguments and returning an integer value.
 * @param a an integer argument.
 * @param s a constant character pointer.
 * @return The test results
 */
 int testMe(int a,const char *s);
```

* **Variables:** When the name of the variable does not explain its usage clearly, comment it. The first line contains a brief, followed by a more detailed description. However, usually, the variable name should be meaningful enough to not required explanations.

```
/**
 * Keeps track of the total number of entries in the table.
 * Used to ensure we do not go over the limit. -1 means
 * that we don't yet know how many entries the table has.
 */
 int num_total_entries_;
```

* **Non-trivial implementations:** Always comment tricky workarounds that cannot be understood with one glance. This makes the work easier in the future. Example:

```
// Divide result by two, taking into account that x
// contains the carry from the add.
for (int i = 0; i < result->size(); ++i)
{
    x = (x << 8) + (*result)[i];
    (*result)[i] = x >> 1;
    x &= 1;
}
```

* **TODO comments:** Use TODO comments for code that is temporary, a short-term solution, or good-enough but not perfect. The programmer that writes a TODO must include either the name or e-mail for contact. If the TODO is due to a future code review or release, make sure to specify the time or occasion when it must be finished, as in "Fix by November 2014" or "Remove when all clients can handle IplImage" for instance.

```
// TODO(matheus.v.portela@gmail.com): Use a "*" here for concatenation operator.
```

### Useful Doxygen tags
For file comments:
* `@file`: Indicates that a comment block contains documentation for a source or header file.
* `@author`: The creator of the file and everyone that modified it throughout history. Each new author should be appended to the end of the authors list.
* `@date`: Date of creation of the file.
* `@copyright`: UnBall copyright message.
* `@brief`: Small one or two lines description
* `@details`: Big description.

For functions and methods:
* `@param`: Explains the purpose of the parameters in a method. May have multiple parameters in one tag if they are strongly correlated, such as `@param x,y,z Coordinates of the position in 3D space`.
* `@return`: What is the function returning, such as `@return The 3D coordinates in cylindrical form`.
* `@attention`: Any special attention before using the method. For example: `@attention: This method must be called after ROS is initialized`.
* `@warning`: Use when the usage of the method that might break the code. For example: `@warning: Using this method with special_rotation may cause screen freeze`.

## Unit testing
Unit tests are small, simple tests written by the developer while writing a particular class or function.  Each individual test exercises a class method or function using a set of “interesting” inputs.  The objective is to verify that the class method or function being tested produces the correct state changes or output for the provided set of inputs.

### Should I write a test?
Tests are great for those interesting and non-trivial functions (don't write tests for getters and setters unless they are non-trivial, for instance). If you need any guidelines on whether a method require a test, ask yourself the following questions. If one or more have a positive answer then consider writing a test.
1. Is it useful to have any example demonstrating the usage of this method?
2. Are you unsure that this function will work?
3. Are there three or more parameters?
4. Did you spend more than 20 minutes writing this function?
5. Is it faster to write a test case than to think whether it's worth testing or not?

### Test guidelines
* Start by most common errors, then go to other tests.
* Write at least one test that shows the function working in the general case, with valid inputs.
* Write at least one test that shows the function handling a set of invalid inputs.
* Test boundary conditions (e.g. sort an empty list, list with single element etc).
* Test for proper state changes and to ensure that data structures remain consistent (e.g. flags are reset appropriately based on object state).

### Common boundary tests
* Numbers: zero, extreme positive, extreme negative
* Data structures: empty, exactly one element, maximum number of elements, duplicate elements, circular structures (that points to itself)
* Searching: no match found, one match found, multiple matches found, everything matches
* Pointers: valid, NULL, 0

### Test framework

The default test framework for the UnBall Robot Soccer Team is **gtest** integrated with **rostest**, which is included in the complete ROS installation. Tutorials and documentation are available here:

* [Writing gtest](http://wiki.ros.org/gtest)
* [Integrating tests with a ROS package](http://wiki.ros.org/rostest/Writing).

## Version control
It is not easy to develop software with many people in a team: everyone needs to be working (preferably) on the same version, and, sometimes, changes across files may conflict. Also, it may be necessary to consult a previous version of a file in order to undo some changes. Therefore, it is a standard approach to use a Version Control System (VCS).

A VCS allows you to: revert files back to a previous state, revert the entire project back to a previous state, review changes made over time, see who last modified something that might be causing a problem, who introduced an issue and when, and more. Using a VCS also means that if you screw things up or lose files, you can generally recover easily. In addition, you get all this for very little overhead.

**Git** is the version control software used by the UnBall Robot Soccer Team.

### Git basic usage

#### Cloning a repository
A project is usually hosted on a Git server, which may be on GitHub, Google Code or even your own computer. Cloning is the act of getting a project from the server and place it in a directory. This is achieved by the command `git clone <url>`, which need to be executed only once.

Example:
`git clone https://github.com/unball/ieee-very-small.git` places the project on the "ieee-very-small" directory.

#### Pulling the newest version
If you already have a cloned repository, it is important to synchronize it to the latest version whenever you start to work. This will avoid merge conflicts due to different versions of the project. The command to get the latest changes is `git pull`.

#### Adding new files
Differently from a Dropbox folder, placing a new file in your project directory is not enough to add it to the project. This is a useful feature since there are lots of files which we should avoid to insert to the project, for instance, executables or object files (only important during compilation). To insert a new file or directory, use the command `git add <file or dir>`. Note that adding a directory is recursive, which means that all files inside it will be added.

Example:
`git add hello_word.cpp` adds the recently created file "hello_word.cpp" to the repository.

#### Committing changes
After working on the project, you should tell the other developers what you changed what the reasoning behind it. In order to do it, you should commit using the command `git commit`. You may commit file by file or all changes using the flag `-a`.

A text editor will appear for you to write a **log**, a small message that describes the modifications. It is really important to write clear and direct log messages, so the others may quickly understand what was modified, and also to show what this commit is about in the project history. The log message may also be written in the command line by using the flag `-m`.

Example:
`git commit -a -m "Created a new class in the simulator for the ball. All tests passed."`.

#### Pushing commits
After committing, there is one last step necessary to upload your modifications to the Git server: the push. Git allows programmers to work offline, which means that all your commits will stay in your computer until they are pushed to the server. This is done by the command `git push`. Usually, it will require your username and password for the GitHub server (where the UnBall Robot Soccer Team is hosted).

### Version control guidelines
* **Commits:** Should be small and change only one thing in the project. It is better to have hundreds of small commits, that are easily reverted if anything goes wrong, than few colossal commits that changes several files at the same time.
* **Branches:** The project must have version branches, such as `v1.0.0`, `v1.1.3` and `v1.2.1`. The main branch must have code that can be used officially by the team in competitions or demonstrations. When fixing bugs, create a new branch for the hot fix and merge it to the version branch later. The [Git documentation](http://git-scm.com/book/en/Git-Branching-What-a-Branch-Is) is pretty good in explaining how the branch system works and to use it.
* **Version number:** The code version number is composed by three numbers. The first one is the main version, which increases only after major architectural changes and need not be backwards compatible with the previous versions. The second one is the major version, which increases after changing big parts of the code or introducing new major features, however, maintaining backwards compatibility with previous versions. The last number is the minor version, which increases after correcting bugs or introducing new minor features.
* **Log messages:** Make the log messages clear and instructive. Any developer should be able to understand what was changed and why by only reading the log.
* **Never commit broken code:** Your code must have passed all tests and yield zero warnings before it can be committed to the project.
* **Always pull the latest changes before start working on the project:** This will avoid merge conflicts.
* **Do not add object or executable files to the project:** They are changed each time the project is compiled and will keep appearing on the commit logs.

### Recommended links:
* [Git interactive tutorial](http://try.github.io/levels/1/challenges/1)
* [GitHub for beginners](http://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1)

## Issue tracking
The GitHub issue system is the preferred way for tracking bugs, proposing enhancements and check each programmer tasks. GitHub provides a really good [article](https://guides.github.com/features/issues/) which explains the issue tracking system.

* When creating an issue, select the proper labels that reflects the issue's nature. For example, an issue called "Optimize HSV color segmentation" may have the labels "vision" and "enhancement".
* When working on an issue, put yourself in the issue's assignee list.
* Closes the issue after it is solved.
* When committing code to the repository, reference the issue in the commit message by using the # sign and using the issue number. Use the keywords `Close`, `Fixes` or `Solves` followed by the issue number.  For instance `Replacing the OpenCV morphologyEx by my own function, which runs faster. Fixes #32`.

## Code review
Code reviews are the chance to ensure consistency and efficiency in the system. They should be done regularly, e.g. monthly or every two months, and count with the effort of the whole team.

* Code reviews can be conducted remotely but, preferably, the whole team should be in the same place to take major decisions faster.
* A code review may have a focus theme. For example: code consistency, documentation, performance or design.
* Preferably, a project design review takes place before the code review. In the project design review, the team may take architectural decisions and change the software project.
* If necessary, open a new branch for the code review and merge it to the main branch when finished.

## References
* [Google C++ Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml)
* [ROS C++ Style Guide](http://wiki.ros.org/CppStyleGuide)
* [PCL Style Guide] (http://www.pointclouds.org/documentation/advanced/pcl_style_guide.php)
* CMU Tartan Racing Guidelines
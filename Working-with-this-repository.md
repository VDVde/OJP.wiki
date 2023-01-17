# Issues
If you want something changed, updated, have question. Then create an issue.

Add the relevant labels (e.g. bug, enhancement). If e.g. the specification should be changed, add the "documentation" label.


# Pull Request creation
It is always good to work directly with the "code" (XSD/XML in this case).

Steps to take
1. make a local copy
![image](https://user-images.githubusercontent.com/24227470/209176380-3bea4528-0108-4b2b-bb69-e2af14402e0b.png)
1. use the current development branch for enhancements and "master" for bug fixes.
![image](https://user-images.githubusercontent.com/24227470/209176465-314e4dfe-68c5-4e07-a6b5-382ae42e16b7.png)

1. create a new branch based on that branch (git checkout next -b <new_branch_name>)
![image](https://user-images.githubusercontent.com/24227470/209176565-dde50372-dcb7-4fa1-a946-5c6369fa316c.png)

1. fetch latest from origin
1. always use Branch>New Branch from the development branch for enhancements and from master for bug fixes.
1. Make sure that your changes are valid (XML Spy or xmllint)
1. Add or update examples if needed to the examples folder
1. Check what changed.
1. For your commits use short and useful names
1. Improve local documentation with xs:annotation
1. Make reference to TRANSMODEL where possible.
1. When creating the Pull request always make sure, that you compare to the right branch (changes_1.1 for improvoments and master for bugs):
![image](https://user-images.githubusercontent.com/24227470/209177340-a9ba20bc-2189-4a5d-a43c-17efaea9e847.png)
1. Always set the option "allow changes by maintainers"
1. Set some reviewers

# Reviewing Pull Requests
1. Usually it is enough to check added (green) or removed (red) lines in the files tab of the PR
![image](https://user-images.githubusercontent.com/24227470/209177751-b67e2c04-5296-4795-b2f1-1057865100a5.png)
1. Always start a review with the green "Start a review"-button
1. Check for typos
1. Check the xs:documentation
1. Check that Transmodel is used for reference
1. Check if the names of elements are right
1. Check if the elements are defined well and encompass the use cases
1. Check if the specification needs to be updated as well
1. Check if that elements are reused.
1. Check if the elements are modeled as they should.
1. Check generated HTML with https://htmlpreview.github.io/

* Changing can be done by using the blue + - sign on given lines (multiple lines can be selected.
* Use the +/- to directly alter the lines in a way that can then be committed (makes it easier)
![image](https://user-images.githubusercontent.com/24227470/209178376-2c790e6e-6599-43a7-b771-ab3d785b9ba3.png)
* Write useful comments
* Approve/Decline or Comment to finalise your review and making your comments visible:
![image](https://user-images.githubusercontent.com/24227470/209178552-3e54bde0-86b0-438c-bc28-0cff730040f3.png)





Hints:
* Always create/update the example XML
* use xmllint to validate the xsd agains the xml examples and with itself

## About

It is common that Network Function packet software needs extra dependencies in order to run. Moreover the BBUs need to connect with the RRH using and specif driver. For that reason OOCRAN allows to storage the drivers in the server and install into the VNF when the operators needs.

## Steps
On the nav side bar under the Catalog section click on Libraries. 
![navside](https://lh6.googleusercontent.com/BluflAIdbE6CcETF78sRRc5tv3629bBjC9g_rlTzaMdYXM5jLKObHI0-5orCIMW4x_26vMEphmeeyQ0=w1366-h644)
On the next page you can check the available libraries and create new ones, take into a count that the Infrastructure Provider can make available public libraries in order to interconnect the VNF with the external hardware. By the order hand the libraries upload by the Operator will remain private.
![list](https://lh3.googleusercontent.com/QfZO5Nr-XNKnS9CW5oU8O9wKPKNmxdoQ2w8hOOnuSU0TDkFctohb3_Cgg3mYZoKERi9QJiwLVsPhwwQ=w1366-h644)

### Upload new Library
First of all click on "Add Library", the following window will be appear. In this section you must write the name and description if you want. 
![info](https://lh6.googleusercontent.com/a0mOthhgDU1OI6xHarmEyXzH1mukjjJcYDcBbTIUkZwXuVgy4ci9U3sGrAiLp0oW4U7BvCg_qW0o8xM=w1366-h644)

At this point OOCRAN support two ways to install libraries:
- Script: install dependencies from Ethernet, it can be usefull for install source code or OS packages.  
- File: allows to upload a file and it's installation script.

On the below images you can see and example:
![script](https://lh3.googleusercontent.com/v-tqKc5dYmFxn77qUfHUz1eRPnD84k-2KyPKkk9qUbYyxQhf1JR0DljabtCQ4VnD6ZzNmnKIkJkP9H4=w1366-h644)
![file](https://lh3.googleusercontent.com/I44Mvtholm3vaENI0or3A0gDET9fXMbu1xvOV0Z5zcmzUo1nE3EeG_zHDFlwP3sojrAZZLqoXTjiuX0=w1366-h644)
 
Once you are fulfill all the fields click on "Add".
![add](https://lh5.googleusercontent.com/hWcVBhgCF8LU4MLYAwhQPwDL2mCnIT0TNmxdaR5oTSyZRwcQXKETneFMXccBVvbPBM0cxaDCRzu7rQs=w1366-h644)

Now on the Libraries list you will see that a new library was added, in this case for this example we added the library as operator then the library is a private one. In order to check the details of this library click on the name.

![description](https://lh5.googleusercontent.com/sfGOOL4ixK_VefQa2T-0QhdDjtlkKb6hSkkTEhdXlYjMzY7Eo--sCP7bNYazqJKBmehdJM6dcW4xEy0=w1366-h644)


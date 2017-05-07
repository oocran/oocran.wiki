## About

Commonly, Network Function packet software needs extra dependencies in order to run. Moreover, the BBUs need to connect with the RRH using an specific driver. For that reason, OOCRAN allows server-side driver storage and installation into the VNF when needed by the Operators.

## Steps
On the nav side bar under the Catalog section click on Libraries. 
![navside](https://lh6.googleusercontent.com/BluflAIdbE6CcETF78sRRc5tv3629bBjC9g_rlTzaMdYXM5jLKObHI0-5orCIMW4x_26vMEphmeeyQ0=w1366-h644)
In the next page you can check the available libraries and create new ones. Take into account that the Infrastructure Provider can make public libraries available in order to interconnect the VNF with external hardware. On the other hand, the libraries uploaded by the Operator will remain private.
![list](https://lh3.googleusercontent.com/QfZO5Nr-XNKnS9CW5oU8O9wKPKNmxdoQ2w8hOOnuSU0TDkFctohb3_Cgg3mYZoKERi9QJiwLVsPhwwQ=w1366-h644)

### Upload a new Library
First of all, click on "Add Library" and the following window will appear. In this section you can write the name and description of the library. 
![info](https://lh6.googleusercontent.com/a0mOthhgDU1OI6xHarmEyXzH1mukjjJcYDcBbTIUkZwXuVgy4ci9U3sGrAiLp0oW4U7BvCg_qW0o8xM=w1366-h644)

At this point, OOCRAN supports two ways to install libraries:
- Script: install dependencies from Ethernet, it can be useful to install source code or OS packages.  
- File: allows to upload a file that contains an installation script.

An example is provided in the images below:
![script](https://lh3.googleusercontent.com/v-tqKc5dYmFxn77qUfHUz1eRPnD84k-2KyPKkk9qUbYyxQhf1JR0DljabtCQ4VnD6ZzNmnKIkJkP9H4=w1366-h644)
![file](https://lh3.googleusercontent.com/I44Mvtholm3vaENI0or3A0gDET9fXMbu1xvOV0Z5zcmzUo1nE3EeG_zHDFlwP3sojrAZZLqoXTjiuX0=w1366-h644)
 
Once all fields are filled in click on "Add".
![add](https://lh5.googleusercontent.com/hWcVBhgCF8LU4MLYAwhQPwDL2mCnIT0TNmxdaR5oTSyZRwcQXKETneFMXccBVvbPBM0cxaDCRzu7rQs=w1366-h644)

Now, on the Libraries list, you will see that a new library was added. For this example we added the library as an Operator, therefore the library is set as private. In order to check the details of a library click on its name.

![description](https://lh5.googleusercontent.com/sfGOOL4ixK_VefQa2T-0QhdDjtlkKb6hSkkTEhdXlYjMzY7Eo--sCP7bNYazqJKBmehdJM6dcW4xEy0=w1366-h644)


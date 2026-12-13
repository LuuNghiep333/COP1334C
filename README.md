# Program Definition
Write a program to validate user passwords based on certain rules. The program should prompt the user to enter a password and check if it satisfies the following conditions: 
* The password must be at least 8 characters long and not exceed 20 characters. 
* The password must contain at least one uppercase letter, one lowercase letter, one digit, and one special character (e.g., @, #, $, etc.).
* The password should not contain spaces or any other characters outside the allowed set.
* The program should use strings to store the password and functions to validate it. It should provide appropriate error messages for passwords that fail to meet the criteria.

As expected, users must follow the syntax to meet all criteria in sequence. In logic, users should consider the password length before checking for typing errors in the password. Besides, users might not be aware of their typing errors or even follow the rules given by the programs. By habit, users will instead input passwords based on memorable patterns for easier access, such as their phone number or their name with their year of birth. Users might never mistype any invalid keyword, but they will never improve password strength with more character variants. Depending on the password difficulty, user passwords are expected to cover only alphabetic characters (either uppercase or lowercase) or digits, and the password length might not even surpass 8 characters. With these guessable patterns, their password strength is inadequate, and they are more likely to be hacked.

Hence, preventing hackers from stealing passwords is always an urgent concern for both programmers and users. Weak defense in password storage systems can occur due to missing security definitions in the syntax or user carelessness about password safety. In this scenario, programmers allow users to have passwords that are “free-will” (could be a few characters or even empty) and are not concerned about how users should manage their passwords. For that reason, instead of providing personal options to users, they blame programmers or the weak protection of the secure system, despite their low responsibility for creating their passwords.

Due to this conflict, programmers must prioritize syntax criteria to keep track of users following rules instead of expecting the user's password to be well-defined. Programmers require testing every possible variant of each character based on the user's password pattern before asking users to type it in specific lengths. Programmers should also list any possible password patterns from users that do not match the requirements to minimize unpredictable input errors from users. With this strategy, users must consider that their password must be filled with valid characters defined by the rules of the program before determining the desired length.

## A. Expectations for User Password
Before checking password length, programmers must list all characters required in this program. These characters range from 33  to 126 in the ASCII  table. Programmers can search detailed lists of character indexes at [lookuptables.com](https://www.lookuptables.com/text/ascii-table). Noticeably, the index range for special characters does not follow the sequence order. Programmers should include function libraries related to string-type variables, such as <cctype>, to search and sort character types.

| Character Types                        | Decimal Index Range                                                        |
| -------------------------------------- | -------------------------------------------------------------------------- |
| Alphabetic Characters                  | Uppercase: 65 - 90,  Lowercase: 97 - 122                                   |
| Digits                                 | 48 - 57                                                                    |
|Special Characters (aka Punctuation)    | Group 1: 33 - 47, Group 2: 58 - 64,  Group 3: 91 - 96,  Group 4: 123 - 126 |

## B. Password Syntax
Next, the password should be customizable but contain at least 1 character of each character type to pass the second requirement. In basic terms, users will fail to set up a password if their password does not include all these character types. Some patterns below will result in dissatisfaction with the criteria.

| Pattern Type             | Example                                                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Numerical Pattern        | 096753428, 98754321, 1111111                                                                                             |
| Alphabetic Pattern       | NguyenVanA, nguyenvana, NGUYENVANA                                                                                       |
| Mixed Numer and Alphabet | alo12345, h3LL0nH1, CODE0365                                                                                             |
| Adding Spacebar          | iD #0909 (In some cases, if users decide to fill a string with spacebar only, that case will be counted  as  an  invalid character error instead of an empty-string error.|
| Punctuation Only         | !@#$%^                                                                                                                   |

Lastly, this program should display instructions to create a password and warning messages when users make input errors. Besides, warning messages should be followed in order. The most important note is that users will only receive one of these messages corresponding to the specific error they are dealing with, since users have read the instructions. The process will be complete when no warning messages are displayed. The guideline below illustrates the flow of the password storage system. 

* Display instructions (1 Time Only: Assume users understand the instructions)
* Ask users to enter a new password
* Check syntax step by step:

| Step | Actions                                                                                                              |
| ---- | -------------------------------------------------------------------------------------------------------------------- |
| 1    | Ask users to input again if the new password contains invalid characters. Else, move to step 2.                      |
| 2    | Ask users to add uppercase letters if the new password doesn't contain any. Else, move to step 3.                    |
| 3    | Ask users to add lowercase letters if the new password doesn't contain any. Else, move to step 4.                    |
| 4    | Ask users to add digits if the new password doesn't contain any. Else, move to step 5.                               |
| 5    | Ask users to add punctuation if the new password doesn't contain any. Else, move to step 6.                          |
| 6    | Ask users to re-enter if the new password's length is not between 8 and 20 characters. Else, store the new password. |

## C. Input Declarations
### 1. Global Variables
| Variables                                        | Usage                                                                                               |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| const int charLengthMin = 8, charLengthMax = 20  | Set up the limitation of password length in the range from 8 to 20 characters.                      |
| int invalidChars                                 | Count invalid characters in newPassword, including spaces. By default, user input records 0 errors. |
| int missCharTypes                                | Decrease if the input includes at least 1 type of valid character. By default, user input misses 4 types in total.| 
| string newPassword                               |  Store User input after the syntax-checking process. By default, it's unassigned.                   |

### 2. Functions for Password Validations
#### a. string addInput()
It receives a password from user input to test if it follows the syntax.  By default, this function will return the value of the user's password if the length of newPassword is greater than 8 characters or less than 20 characters. This function includes  1  sub-function to check for invalid and missing character types. In addition, the password length will always be assigned  0  until the requirements in the sub-function are satisfied.
| Variables / Functions               | Usage                                                                                                              |
| ------------------------------------| ------------------------------------------------------------------------------------------------------------------ |
| string newInput                     | Assign the value of newPassword to test syntax in the sub-function and later extract the length of newInput. By default,  the length of newInput will be 0  until invalidChars and missCharTypes = 0. |
| int limitMin, limitMax, charsLength | LimitMin receives the value of charLengthMin. LimitMax receives the value of charLengthMax.  charsLength will count the length of newInput. By default, this function will not return newInput when charLength = 0 until charLength is in the range from limitMin to limitMax. |

#### b. void checkInputSyntax()
It tests whether the password misses any valid character types or includes any invalid characters. By default, the function addInput()  can only extract the actual password length until checkInputSyntax()  checks if the password has all valid character types and no invalid characters are counted. 
| Variables / Functions                                      | Usage                                                                                        |
| ---------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| string newStr                                              | Test input from newInput if newInput includes all valid character types and excludes invalid characters. If not, charLength will always be 0. |
| char randomChar                                            | Scan each character in newStr.  If randomChar is an invalid character, invalidChars will increase by 1. |
| int includeUpper, includeLower, includeDigit, includePunct | If any of these character types are included at the first scan while randomChar is scanning,  then that type remains the value 1 throughout the loop. If all these variables are equal to 1, missCharTypes should be 0. |

## D. Exception Handling
Despite the high definition of the syntax, it should be noted that the input range cannot cover and deal with all unrecognizable inputs such as extended  ASCII characters (Example: Ç, Æ, ¼, Σ, etc.) or shortcut keys such as copy, cut, and paste. By logic, these characters are invalid for creating passwords  and technically cause programs to end the program execution or display incorrect outputs. Therefore, the program should display at least a confirmation  message to indicate that the password setup is complete to prevent these unpreventable errors.

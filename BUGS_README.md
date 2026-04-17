Eliasaf Gonzalez
fixed the 21 bugs in the code and this is everything i fixed 


Bug #1 – The project was using the wrong package version, so I changed it to match the correct framework.

Bug #2 – The CORS settings were missing a rule to allow all origins, so I added it.

Bug #3 – The CORS policy was created but not being used, so I made sure the app actually applies it.

Bug #4 – There was a missing quotation mark in an email, which caused an error, so I fixed it.

Bug #5 – There was an extra catch block that wasn’t needed, so I removed it.

Bug #6 – A required service wasn’t registered, so I added it so the program can run correctly.

Bug #7 – The code was assigning a value instead of comparing it, so I corrected it.

Bug #8 – Same issue as before, where assignment was used instead of comparison, so I fixed it.

Bug #9 – A condition was missing the correct comparison, so I corrected it.

Bug #10 – There was no check to stop a user from borrowing the same book twice, so I added one.

Bug #11 – The program allowed duplicate books to be added to a member, so I prevented that.

Bug #12 – Books could be deleted even if they were still being used, so I added a rule to stop that.

Bug #13 – There was no check for duplicate emails when updating a member, so I added validation.

Bug #14 – ISBN could be left empty, so I added a check to require it.

Bug #15 – The published year could be invalid, so I added a rule to make sure it’s correct.

Bug #16 – Negative numbers were allowed for available copies, so I fixed that.

Bug #17 – Some services were set to the wrong type, so I changed them to the correct setting.

Bug #18 – Member names could be empty, so I added a check to prevent that.

Bug #19 – Emails were not being checked properly, so I added validation for empty and invalid emails.

Bug #20 – The response for creating something was not using the best format, so I updated it.

Bug #21 – The wrong HTTP method was used, so I changed it to match the correct action.
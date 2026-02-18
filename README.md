# EX4: Intro to Open-Source Tapeout
Your submission should include:

* Task 1: Nothing
* Task 2: Submit a link to your GitHub directory with a passing version of RangeFinder
* Task 3: Add two files, proposal_main and proposal_backup.  These can be PDFs or text files.  Include the information in the proposal_example.txt file

## Turning Stuff In
To submit this lab, follow these steps:

:one: Create a branch of the commit you want to submit, naming it as your final commit and push it to GitHub. Tag it as well.
```shell
git branch gradescope_final
git checkout gradescope_final
git add --all
git commit -m "My final submission. Yay, I'm done!"
git push -u origin gradescope_final
git tag -a final -m "Final submission for 18244 EX4"
git push --tags
```
:two: Log onto Gradescope and select the EX4 assignment.

:three: Submit via GitHub by linking your GitHub account. I’m assuming you have a GitHub account; if not, you should get one. You will only need to do this step once. Future projects will already have this linkage in place.

Please ensure the 18-244/644 class is selected, otherwise you won’t be able to select your repository. You may have to press "Request," and then you should see the checkmark next to the 18-244/644 organization.

![GS1_Select](./images/GS1_Select.png)

:four: Select the repository you want to submit.

![GS3_ChooseRepo](./images/GS3_ChoseRepo.png)

:five: Select the "gradescope_final" branch that you want to submit.

:six: Press submit!

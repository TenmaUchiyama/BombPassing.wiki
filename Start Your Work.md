So this page introduce the steps to commense your task according to your issue.

# 1.Check your issue and the issue number

Firstly, you have to check your issue that you intend to work on.
You can check all the issues on issue tab.

![issue-location](images/issue.jpg)

Once you click the issue, you can go to the issue page. Please check if you are actually an assignee of the issue on the left side of the window. Also, check the issue detail to see what is the main task and don't forget to memorize the issue number, in this case #1.

![issue-detail](images/issue_detail.jpg)

# 2. Create Your Working Branch

After you check your issue and issue number, you need to create a new branch to workd on. Branch should be derived from <b> develop</b> branch as follows. (The following example is using Github Desktop)

![create-new-branch](images/new_branch.jpg)

Name should follow the following format:

> your-name/issue-number_branch-title

e.g.

> tenma/#1_ball_rolling_with_gyro

then now you can work on your branch.

### Please Note

I created the folders for each of you in Assets>Development>[your-folder]. Please edit your wok in your own folder. Don't edit Main.

![create-folder](images/workdir.jpg)

# 3. Push Your Branch

After you complete your work, please push your project to github. Please make sure develop branch is <b style="color:red">NOT</b> selected.

![pull-request-button](images/push_branch.jpg)

# 4. Create a Pull Request

After you push your own branch. "Create a Pull Request" button may show up on Github window. So click the button.

![pull-request](images/pull_request_button.jpg)

When you click the button, the pull request window shows up.
<b style="color:red;">\*CAUTION: MY FAULT, EXAMPLE WINDOW SELECTS THE PROJECT BUT PLEASE DON'T</b>.

1. Firstly, please fill in the right had sides. Select a someone who manages the project as review, select yourself as assignees, and same Label as issue, in this case, enhancement.

2. Explain the main content of the completed task in as much detail as possible for easier review

3. Select the issue number your working on, in this case #1.

4. Please select the folder or file path that has changes your applied. you can copy the path by right click on the file or folder and select copy path.

![copy-path](images/copy_path.jpg)
![pull-request](images/pull_request_form.jpg)

And the click the create pull request, and done.

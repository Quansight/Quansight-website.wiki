For all content/assets changes/additions/removals to the LLC site, please follow the workflow below.

**NOTE:** This workflow is a work in progress, and will almost certainly change over time. Please check back here on a ~regular basis to ensure you are following the current best practices.

----

1. Open the page to be modified within Storyblok.
2. In the right-hand editing pane, (1) switch to the "Status" tab and (2) click to change the "Workflow stage".

![Storyblok edit pane showing locations of "Status" tab and "Change" link for workflow stage](https://user-images.githubusercontent.com/11325439/178061479-610a39df-97ce-4ed7-ab5e-a2b12b77f8c0.png)

3. (1) Change the workflow stage to "Drafting", (2) select yourself under "Assign to: User(s)", and (3) click "Submit".

![Storyblok edit pane dialog for changing workflow stage and assigning user(s)](https://user-images.githubusercontent.com/11325439/178062340-83a0cc42-8049-4989-a9f0-f51751861294.png)

4. Make all of the desired changes to the page in Storyblok. Save your work as often as you like, but **do not** Publish. If you do accidentally click "Publish", Storyblok should complain about the workflow stage and refuse to carry out the publish action.

5. If you should need to see what the fully rendered page looks like while you are working:

    a. Follow steps 2. and 3. above, but change the workflow stage to "Reviewing".

    b. Immediately follow steps 2. and 3. a second time, to change the workflow stage back to "Drafting".

    c. Wait 4-5 minutes for the Vercel build to complete, and then check the page you're working on at https://quansight-consulting-staging.vercel.app

6. Repeat steps 4. and 5. as needed to finalize your changes.

7. If your changes require review from someone else:

    a. Follow steps 2. and 3. to change the workflow stage to "Reviewing".

    b. Wait 4-5 minutes

    c. Confirm that the build at https://quansight-consulting-staging.vercel.app reflects your changes.

    d. Notify the person/people who need to review the changes to review them at https://quansight-consulting-staging.vercel.app.

8. If needed, repeat steps 3. through 7. until the changes receive final approval.

9. 

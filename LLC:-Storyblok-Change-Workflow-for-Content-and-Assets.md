# THIS PAGE IS OUTDATED

Do not use; please wait for forthcoming future guidance as we work on a refined Storyblok/Vercel setup and workflow.

----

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

    b. Wait 4-5 minutes for the Vercel build to complete.

    c. Confirm that the built site at https://quansight-consulting-staging.vercel.app reflects your changes.

    d. Notify the person/people who need to review the changes to review them at https://quansight-consulting-staging.vercel.app.

8. If needed, repeat steps 3. through 7. until the changes receive final approval.

9. Follow steps 2. and 3. to change the workflow stage to "Ready to Publish".

10. Click "Publish" to publish the changes within Storyblok.

11. Wait 6-8 minutes, then check the built site at https://quansight-consulting.vercel.app (note the different URL here) to confirm that your changes appear and are correct.

12. Edit the [LLC `CHANGELOG.md` file](https://github.com/Quansight/Quansight-website/blob/develop/apps/consulting/CHANGELOG.md) to add an entry for the Storyblok changes ***at the top of the file***, using the format:

```
{date}

Via Storyblok:

    - {item 1}

    - {item 2}
```

13. Commit the changes to the `CHANGELOG.md` file ***in a new branch, and start a pull request***.

![Github interface for committing changes and creating PR branch](https://user-images.githubusercontent.com/11325439/178071314-403f3fbe-8655-4d26-8244-1c09a41534c9.png)

14. On the next page, click to create the pull request.

15. Notify the development team (currently [@gabalafou](https://github.com/gabalafou)) that a Storyblok-only pull request is ready for merge. They will shepherd the pull request through a merge to `develop`, and then a merge to `main`, and will request your confirmation at multiple points that your changes have successfully built into the website. After the merge to `main`, the changes will be live on the publicly-viewable site at https://quansight.com.

Date: June 20, 2022. This page is applicable until early July 2022.

Target website launch date: July 8.

* All **issues** are in the repo, whether they are Consulting or Labs, and whether they are owned by Naturaily or Quansight.
* All **pull requests** in the repo need to be reviewed by Naturaily. This is to help guide the development team at Quansight.
* Issues that Naturaily is responsible for are labeled as `owner: naturaily`.
* Issues that Quansight plans to handle are labeled as `owner: quansight`.
* Issues where ownership is not yet attributed have **neither** `owner: ...` label.

All issue ownership is **nonfinal** pending discussion/negotiation between Quansight and Naturaily.

There is a hierarchy of priorities for these issues, as follows, for issues that either (i) have undecided ownership or (ii) are currently owned by Naturaily. Within each priority level (blocker/high/medium/low), issues applying to **both** the LLC and Labs sites take priority over issues relevant only to one site.

Note: Issues claimed by Quansight are excluded from the below searches, to simplify Quansight/Naturaily discussion.

## Launch blockers 

Cannot launch website if these are not fixed.

1. [Launch blocker for both Consulting and Labs](https://github.com/Quansight/Quansight-website/issues?q=is%3Aopen+is%3Aissue+label%3A%22area%3A+launch+%F0%9F%9A%80%22+-label%3A%22owner%3A+Quansight%22+label%3A%22LLC+%F0%9F%A4%9D%22+label%3A%22labs+%F0%9F%94%AD%22+). These issues are found by a search with the following filters applied: label:"area: launch 🚀" -label:"owner: Quansight" label:"LLC 🤝" label:"labs 🔭" . *Note the `-` before `-label:"owner: Quansight"`, which **excludes** issues marked with "owner: Quansight".*
2. [Launch blocker for either Consulting or Labs](https://github.com/Quansight/Quansight-website/issues?q=is%3Aopen+is%3Aissue+label%3A%22area%3A+launch+%F0%9F%9A%80%22+-label%3A%22owner%3A+Quansight%22+). Filters: label:"area: launch 🚀" -label:"owner: Quansight" 

## High and medium priority 

We want to fix these before launch but can probably launch without them fixed.

3. [High priority for both Consulting and Labs](https://github.com/Quansight/Quansight-website/issues?q=is%3Aopen+is%3Aissue+-label%3A%22owner%3A+Quansight%22+label%3A%22priority%3A+high+%F0%9F%8C%8B%22+label%3A%22LLC+%F0%9F%A4%9D%22+label%3A%22labs+%F0%9F%94%AD%22+). -label:"owner: Quansight" label:"priority: high 🌋" label:"LLC 🤝" label:"labs 🔭" 
4. [High priority for either](https://github.com/Quansight/Quansight-website/issues?q=is%3Aopen+is%3Aissue+label%3A%22priority%3A+high+%F0%9F%8C%8B%22+-label%3A%22owner%3A+Quansight%22+). -label:"owner: Quansight" label:"priority: high 🌋" 
5. [Medium priority for both](https://github.com/Quansight/Quansight-website/issues?q=is%3Aopen+is%3Aissue+label%3A%22priority%3A+medium+%E2%9B%B0%22+label%3A%22LLC+%F0%9F%A4%9D%22+label%3A%22labs+%F0%9F%94%AD%22+-label%3A%22owner%3A+Quansight%22+). -label:"owner: Quansight" label:"priority: medium ⛰" label:"LLC 🤝" label:"labs 🔭" 
6. [Medium priority for either](https://github.com/Quansight/Quansight-website/issues?q=is%3Aopen+is%3Aissue+label%3A%22priority%3A+medium+%E2%9B%B0%22+-label%3A%22owner%3A+Quansight%22+). -label:"owner: Quansight" label:"priority: medium ⛰" 

## Low priority = post launch

7. [Low priority for both](https://github.com/Quansight/Quansight-website/issues?q=is%3Aopen+is%3Aissue+label%3A%22priority%3A+low+%F0%9F%8F%9D%22+label%3A%22LLC+%F0%9F%A4%9D%22+label%3A%22labs+%F0%9F%94%AD%22+-label%3A%22owner%3A+Quansight%22+). -label:"owner: Quansight" label:"priority: low 🏝" label:"LLC 🤝" label:"labs 🔭" 
8. [Low priority for either](https://github.com/Quansight/Quansight-website/issues?q=is%3Aopen+is%3Aissue+label%3A%22priority%3A+low+%F0%9F%8F%9D%22+-label%3A%22owner%3A+Quansight%22+). -label:"owner: Quansight" label:"priority: low 🏝" 

The same hierarchy applies for Quansight team. The only difference is the `owner:` label.

Some useful views created by @trallard:

- [A project board showing open, unassigned issues and PRs that are labeled owner:naturaily](https://github.com/orgs/Quansight/projects/18/views/4)
- [Labs website launch milestone](https://github.com/Quansight/Quansight-website/milestone/1)

# Welcome to the charlih wiki!

## Q&A

### Q1: The custom domain via CNAME is not working even updated the DNS on purchased provider?

### A1: 

If you configure a custom domain (via CNAME), remove AKA using # to mark the BASE_URL environment variable from deploy.yml 

charlihchen/charlih/CNAME : charlih.com

charlihchen/charlih/.gitHub/workflows/deploy.yml

```diff
.....
      - name: Build HTML Assets
        # Remove BASE_URL if using a custom domain (CNAME)
-       # env:
-        # BASE_URL: /${{ github.event.repository.name }}
        run: myst build --html
.....
```

### Q2: Why there is no Banner, Primary Sidebar, Secondary Sidebar, Website Header, Website Footer section areas?
### A2:

Have to enable the personal website repository on GitHub from "**Settings**" >> "**Pages**" >> select "**GitHub Actions**" under "Build and deployment" section

"**Re-run jobs**" from deploy shows in red color. To fix all error and "**Re-run job**" till no error email to you.


### Q3: Why the new created md file display in plain text on browser?
### A3:

Have to set the md file path under "toc:" section on myst.yml and then re-run the deploy task for GitHub.

```
toc:
    - title: A
      children:
        - file: A/A.md
          hidden: true
```

### Q4: New browser TAB on MD syntax
### A4:

Note: The {:target="_blank"} syntax is not supported in all Markdown environments. 

For example, it does not work on GitHub (GitHub Flavored Markdown).

Solution: <html><a href="pages/dog/dog.md" target="_blank">Dog</a></html>

### Q5: Is it better to use "img" instead of "images" on [A-Z] folders?
### A5:

Should be. The "img" will sorter URL.

### Q6: How to enable as developer for your GitHib account?
### A6: https://docs.github.com/en/apps/maintaining-github-apps/activating-optional-features-for-github-apps

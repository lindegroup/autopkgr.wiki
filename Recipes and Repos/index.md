AutoPkgr can help you find recipes for the apps you want. To use recipes, you must add the repo that contains each recipe, plus any repos that contain its parent recipe(s). For security and ease of maintenance, we recommend adding only the repos you need.

## Searching for recipes

1. In the __Recipes & Repos__ tab, enter the name of the app into the "Search for a recipe on GitHub" field, and click __Search__.

    ![Search for a Recipe](https://github.com/lindegroup/autopkgr/raw/master/doc-images/recipe_search1.png)

2. From the list of results, select your desired recipe. If the repo is not already added (as shown by the green indicator), then click __Add Repo__.

    ![Add a Repo](https://github.com/lindegroup/autopkgr/raw/master/doc-images/recipe_search2.png)

3. Click __Close__ to return to the recipe list. Then you should see the newly-added recipe in your available recipes list.

Rather than adding the newly-added recipe to your AutoPkg run schedule (by checking it), we recommend creating an override. Read the section below.

### How to choose the best recipe

For certain search results, you may find that there are multiple recipes with the same name, and you're not sure which one to choose. The best way to select which recipe you want to use is to read and understand the contents of the recipe, and use whichever one best matches your needs.

However, here's a shorthand guide for selecting recipes. Follow this advice at your own risk:

Positive things to look for:

- Recipes in the autopkg/recipes repo are generally well trusted and widely used
- Recipe repos that are well maintained by their author (check the number of outstanding pull requests)
- Recipe only uses "core" processors, and as few as possible

Negative things to watch out for:

- Typos and inconsistent formatting
- Organization-specific variables
- Custom processors (not a dealbreaker, but requires deeper inspection)
- Preinstall/postinstall scripts (again, not a dealbreaker, but look closer)
- Read the description of the recipe to make sure it's not planned to be deprecated
- Read the repo's README to make sure it's not planned to be deprecated

If you're still not sure, pop into the [MacAdmins](http://macadmins.org) Slack and join the #autopkg room.

## Creating/editing recipe overrides

Although you can run recipes themselves, it's conventional practice to create an override and include the override in your schedule. There are two reasons for this:

- The AutoPkg trust info features in AutoPkg version 1.0.0 and higher require using overrides. Running recipes or overrides without trust info will result in a recurring warning during AutoPkg runs, which will no doubt bother you.
- The purpose of a recipe override is to change certain preset variables to match your organization's needs. For example, you may want Firefox to be in a category called "Web Browsers" in your Managed Software Center app or Self Service app. An override is where you set that category.

In AutoPkgr, we've tried to simplify the process of creating and editing AutoPkg recipe overrides.

1. Right-click the newly-added recipe and choose __Create Override__. Give it a name (or leave the name as is) and click __OK__.

2. Click the checkbox next to the new override recipe, and it will be included in future scheduled AutoPkg runs.

If you wish to edit the override later, right-click the override in the recipe list and choose __Open Recipe Override__. The override will open using your preferred text editor.

To select which text editor to use when editing overrides, go to __Folders & Integration > Configure AutoPkg > Recipe/Override Editor__.

When you update recipe repos, you'll also need to update the trust information in some recipe overrides. AutoPkgr does not currently provide a way to add or update trust information, so we recommend manually using the `update-trust-info` verb in AutoPkg 1.0.0+ for that purpose. [You can read more about recipe trust information on the AutoPkg wiki](https://github.com/autopkg/autopkg/wiki/Autopkg-and-recipe-parent-trust-info).

## Adding parent repos

In addition to adding the recipe itself, you'll need to add any repos that contain its parent recipes. The parent recipes are often in the same repo as the recipe itself, but it's not uncommon for a munki recipe to be based on a download recipe in a different repo. In fact, jss recipes are sometimes based on a pkg recipe, which is based on a download recipe, and all three are in different repos. You'll have to follow the chain back.

AutoPkgr visually indicates when you're missing parent recipes by displaying a ⚠️ icon to the right of the recipe in the list. Right-click on the recipe to see the identifier of the parent, which usually gives you a clue as to which repo it belongs to.

## What if I can't find a recipe for my app?

Don't see a recipe for an app you use? Use [Recipe Robot](https://github.com/homebysix/recipe-robot) or [write one manually](https://github.com/autopkg/autopkg/wiki/Recipe-Format)!

## Running individual recipes

If you want to run a single recipe once, simply right-click on a recipe and choose __Run This Recipe Only__.

![Running individual recipes](https://github.com/lindegroup/autopkgr/raw/master/doc-images/individual_recipe_run.png)

If any recipe you're running is a .munki recipe, AutoPkgr will also run the MakeCatalogs.munki recipe. (See the [Integration with Munki](#integration-with-munki) section below for details on MakeCatalogs.munki.)

AutoPkgr can help you find recipes for the apps you want. To use recipes, you must add the repo that contains each recipe, plus any repos that contain its parent recipe(s). For security and ease of maintenance, we recommend adding only the repos you need.

## Searching for recipes

1. In the __Recipes & Repos__ tab, enter the name of the app into the "Search for a recipe on GitHub" field, and click __Search__.

    ![Search for a Recipe](https://github.com/lindegroup/autopkgr/raw/master/doc-images/recipe_search1.png)

2. From the list of results, select your desired recipe. If the repo is not already added (as shown by the green indicator), then click __Add Repo__.

    ![Add a Repo](https://github.com/lindegroup/autopkgr/raw/master/doc-images/recipe_search2.png)

3. Click __Close__ to return to the recipe list. Then you should see the newly-added recipe in your available recipes list.

Rather than adding the newly-added recipe to your AutoPkg run schedule (by checking it), we recommend creating an override. Read the section below.

## What if I can't find a recipe for my app?

Don't see a recipe for an app you use? Use [Recipe Robot](https://github.com/homebysix/recipe-robot) or [write one manually](https://github.com/autopkg/autopkg/wiki/Recipe-Format)!

## Running individual recipes

If you want to run a single recipe once, simply right-click on a recipe and choose __Run This Recipe Only__.

![Running individual recipes](https://github.com/lindegroup/autopkgr/raw/master/doc-images/individual_recipe_run.png)

If any recipe you're running is a .munki recipe, AutoPkgr will also run the MakeCatalogs.munki recipe. (See the [Integration with Munki](#integration-with-munki) section below for details on MakeCatalogs.munki.)

To use recipes, you must add the repo that contains each recipe, plus any repos that contain its parent recipe(s). For security and ease of maintenance, we recommend adding only the repos you need.

## Searching for recipes

1. In the __Recipes & Repos__ tab, enter the name of the app into the "Search for a recipe on GitHub" field, and click __Search__.

    ![Search for a Recipe](https://github.com/lindegroup/autopkgr/raw/master/doc-images/recipe_search1.png)

1. From the list of results, select your desired recipe. If the repo is not already added (as shown by the green indicator), then click __Add Repo__.

    ![Add a Repo](https://github.com/lindegroup/autopkgr/raw/master/doc-images/recipe_search2.png)

    (Not sure which one to choose? Check out the [[Choosing the Best Recipe]] page.)

1. Click __Close__ to return to the recipe list.

1. Filter the recipe list for the name of the app you just added.

1. Right-click and __Create Override__ on the recipe you wish to use.

1. Check the box on the override to add it to your AutoPkg run schedule.

For more information about overrides, skip ahead to the [[Overrides and Trust Info]] section.

Also be sure to add any repos that contain parent recipes. For details, check out the [[Managing Parent Repos]] section.

## What if I can't find a recipe for my app?

Don't see a recipe for an app you use? Use [Recipe Robot](https://github.com/homebysix/recipe-robot) or [write one manually](https://github.com/autopkg/autopkg/wiki/Recipe-Format)!

Query autopkg's search-directories using `defaults read com.github.autopkg RECIPE_SEARCH_DIRS` and put your own, local recipe into one of these search-directories.

Keep in mind there are a handful of AutoPkg recipe repositories that don't live in the AutoPkg organization on GitHub (and therefore don't appear in search results). Here are two of them:

- [arubdesu/microsoft-recipes](https://github.com/arubdesu/microsoft-recipes)
- [facebook/Recipes-for-AutoPkg](https://github.com/facebook/Recipes-for-AutoPkg)
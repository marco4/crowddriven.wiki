#  Customizing
## Adding Pages
The whole template is based on Tiles to add specific content on the main-page. The used tiles are findable in the `component` folder within the Views directory. If a whole new page needs to be created use one of the example jsp file and add a new controller, create a method with a @RequestMapping that listens to a specific URL, and return the name of the view. Use a ModelMap argument to supply the view with data. Again, you can look at existing controllers for plenty of examples.

## Change / add ranks
In the MySQL table `ranks` the `imageURL`, `name` and `scoring` threshold can be changed. The webpage with explanation and graphical interface is findable in `src\main\webapp\WEB-INF\views\component\ranks-container.jsp`.

The calculation of the rank is every time done when an user becomes in the recap page or check out the leaderbords or profile page. Once a new scoring for a rank is achieved the id of the rank is updated in the table `User` in the column `rank_id`. The assigned repo of the calculation can be find under: `src\main\java\nl\crowddriven\repositories\Rankrepository`

## Customizing Channels
Within the table `Video` of the DB channels can be assigned to the added clips. In our project this function is used to have a distinction in the clips according to its season. So it is possible to prevent spoilers to the users of the platform. In the folder with views channel selection of the channel is done via an AJAX request for the different loaded video sliders via `src\main\webapp\WEB-INF\views\component\campaign-container.jsp`.


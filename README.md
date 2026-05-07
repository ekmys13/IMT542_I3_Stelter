# IMT 542 Assignment I3
Em Stelter, 5/7/2026

### Application Details
This is a fairly basic application that will upload a csv file from the WA Open Data Portal and create a bar chart of the most popular items circulated in the Timberland Regional Library District's "Library of Things". According to the dataset's About page, "The Library of Things is a collection of backpacks, kits, and other treasures for TRL cardholders to check out and try" (https://data.wa.gov/Culture-and-Community/Library-of-Things-Circulation/wvci-n6qi). I've recently learned in a session at the 2026 WLA Conference that similar Library of Things collections exist in other WA State libraries like the Port Townsend library, which offers bear kits for folks camping in Olympic National Park, among other things. The concept of a library of things intrigues me as interested in community resource-sharing projects. This notebook is a simple example of how a library with similar unusual collection items might visualize its most in-demand collection items.

### How to Use
This is a fairly simple Jupyter notebook. You can fork this repository, use it to set up a project in your IDE of choice, and run the code in the notebook, and you should be able to download a png of the bar chart directly from the code output (by clicking on the camera icon). You should have access to the notebook script and the relevant csv file; you should not have to download the csv file from its source.

### Required Libraries & Dependencies
- Pandas (creating the dataframe and pulling the top 10 most circulated items)
- Plotly Express (for creating the interactive chart)
The chart liquid tag doesn't work by default because there are 2 JavaScript files that weren't included in the open source portals release by Microsoft. These files come from the [Highcharts](https://www.highcharts.com/products/highcharts/) charting library, which is released under several licences - multiple paid commercial licenses and one free non-commercial license, none of which are suitable for redistribution in an open source project such as this.

Here are steps that can be taken to update the code base to enable the charting functionality, after complying with the licensing:

1. Download and save these files to the `/js/charts/highcharts` folder in the `MasterPortal` project:
    - `https://code.highcharts.com/4.2.6/modules/funnel.js`
    - `https://code.highcharts.com/4.2.6/highcharts.js`
2. Open the properties of the `MasterPortal` project and add these conditional compilation symbols in the Build tab:
    - `HIGHCHARTS`
    - `HIGHCHARTSFUNNEL`
    ![image](https://user-images.githubusercontent.com/10599498/34322852-7e833ebe-e7f8-11e7-9d87-882d36162160.png)
3. Build the project
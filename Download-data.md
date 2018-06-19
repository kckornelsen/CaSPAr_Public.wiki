These are the steps to download data:

1. Create an account
2. Identify product of interest
3. Submit request

The details can be found below. If you face any problems please contact the <a href="mailto:caspar.data@uwaterloo.ca">CaSPAr support</a>.

## Create an account


## Identify product of interest


## Submit request

Go to the CaSPAr webpage <a href=caspar-data.ca>caspar-data.ca</a> and click on `DATA PORTAL` in the upper right corner of the webpage.

<figure>
    <p align="center">
    <img src="https://github.com/kckornelsen/CaSPAr_Public/wiki/images/download/1_caspar-data_webpage.png" width="70%" height="70%" />
    </p>
</figure>

Then select the product you are interested in by selecting the register.

<figure>
    <p align="center">
    <img src="https://github.com/kckornelsen/CaSPAr_Public/wiki/images/download/2_select_product.png" width="70%" height="70%" />
    </p>
</figure>

Then you have to decide whether you want to draw the domain of interest yourself (--> click "pen" icon in the bottom) or you have a shape file available to upload (--> click "upload" icon in the bottom). Here we will use the upload shape file option.

<figure>
    <p align="center">
    <img src="https://github.com/kckornelsen/CaSPAr_Public/wiki/images/download/3_select_shape_or_draw.png" width="70%" height="70%" />
    </p>
</figure>

Then you will have to get through the popup window that just opened. Start with adding your credentials. This is your CaSPAr username and password.

<figure>
    <p align="center">
    <img src="https://github.com/kckornelsen/CaSPAr_Public/wiki/images/download/4_credentials.png" width="70%" height="70%" />
    </p>
</figure>

Now you can upload the shape file by clicking `Add Shapefile`. The shape file needs to be in a *.zip file containing the single files such as *.shp, *.sbx, *.prj etc.

<figure>
    <p align="center">
    <img src="https://github.com/kckornelsen/CaSPAr_Public/wiki/images/download/5_select_shapefile.png" width="70%" height="70%" />
    </p>
</figure>

Once it is successfully uploaded you will see the domain highlighted.

<figure>
    <p align="center">
    <img src="https://github.com/kckornelsen/CaSPAr_Public/wiki/images/download/6_uploaded_shapefile.png" width="70%" height="70%" />
    </p>
</figure>

The next step is to select the variables you wish to retrieve. 

<figure>
    <p align="center">
    <img src="https://github.com/kckornelsen/CaSPAr_Public/wiki/images/download/7_select_variables.png" width="70%" height="70%" />
    </p>
</figure>

Then you can select the forecast horizons. The horizons are given in hours. Please note that precipitation is accumulated since the beginning of the forecast (all products except CaPA). If you are interested in the precipitation rates you might want to download also the forecast horizons preceding the horizon you are actually interested in.

<figure>
    <p align="center">
    <img src="https://github.com/kckornelsen/CaSPAr_Public/wiki/images/download/8_select_horizons.png" width="70%" height="70%" />
    </p>
</figure>

Then you have to select the issues you are interested in. Please note that all times are given in Coordinated Universal Time (UTC). You also have to specify the time period you wish to download. The example below is requesting all forecasts of September 2017. 

<figure>
    <p align="center">
    <img src="https://github.com/kckornelsen/CaSPAr_Public/wiki/images/download/9_select_issues_period_execute.png" width="70%" height="70%" />
    </p>
</figure>

Last, you click the execute button. The processing might take a while depending on the complexity of your request. Your request is checked regarding feasibility. You are only allowed to submit requests of up to 1TB. If the request is feasible you will see a summary string of your request.

<figure>
    <p align="center">
    <img src="https://github.com/kckornelsen/CaSPAr_Public/wiki/images/download/10_submitted.png" width="70%" height="70%" />
    </p>
</figure>

This string contains the request ID. In the example below it is `julemai_135`. You might want to record this ID in case you have problems retrieving the data. Please always specify this request ID when you contact the <a href="mailto:caspar.data@uwaterloo.ca">CaSPAr support</a>.

You will receive an email with a Globus link once your request is processed. 

<figure>
    <p align="center">
    <img src="https://github.com/kckornelsen/CaSPAr_Public/wiki/images/download/11_email_download_link.png" width="70%" height="70%" />
    </p>
</figure>

The processing time depends on the load of the backend and the complexity of your request. If you haven't heard back 24h after you submitted your request, you may want to contact the <a href="mailto:caspar.data@uwaterloo.ca">CaSPAr support</a> specifying your request ID.


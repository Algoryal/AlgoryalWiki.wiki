<script>
function Get(yourUrl){
    var Httpreq = new XMLHttpRequest(); // a new request
    Httpreq.open("GET",yourUrl,false);
    Httpreq.send(null);
    return Httpreq.responseText;          
}
function GetFromAPI(url, key, html_id) {
    var json_obj = JSON.parse(Get(url));
    document.getElementById(html_id).src = json_obj.key;
}  
</script>
<img id="banner" src="" alt="AlgoryalAPI">

> The AlgoryalAPI is the core of all Algoryal projects. The API is accessible by anyone but is designed for internal use. We use the API to access descriptions, titles, lists, social links, and resources. The API is the central information container for the company.

# How We Use The API

We have developed tools for accessing data from the API. We have a Python module and a few tools for accessing the API via JS and Jekyll. All of our tools are available on **GitHub** and are licensed under the _GNU GPL v.3.0_.

# How The API Works

The API consists of a _Firebase Real-time Database_ containing all information. We access the data by simply doing requests to the database's **JSON** files. It works like this:

* We store some basic and general info about the company in the database in a bucket called: "Info". 
* We can access the data by going to this URL: `https://algoryalapi.firebaseio.com/Info.json`.
* The URL consists of a _firebase-url_, a _sub-folder/bucket_ and a _.json extension_.

<scipt>
GetFromAPI("https://algoryalapi.firebaseio.com/Media/Banners.json", "api_banner", "banner")
</script>

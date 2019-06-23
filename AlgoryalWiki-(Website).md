![Algoryal Wiki](https://algoryal.github.io/AlgoryalResources/Images/WIKI-BANNER-TRANSPARENT.png)

# Managing the Wiki Website

The website is built using HTML5 with the Vue.js framework. This article will explain how the wiki is managed, this includes things like adding new pages, updating pages, working with the AlgoryalAPI, and so on...

## Structure

The website is structured like this:
`
.
└── AlgoryalWiki
    ├── LICENSE
    ├── README.md
    └── docs
        ├── Pages
        │   ├── algoryalapi.html
        │   ├── algroyalwiki.html
        │   └── home.html
        ├── components
        │   └── sidebar.vue
        ├── css
        │   └── style.css
        ├── index.html
        └── js
            ├── main_vue.js
            └── setFavicon.js
`
The GitHub repo has a /docs folder where the website source files are located. There are a few folders and files in the docs folder, here is a quick overview:
* The Pages 
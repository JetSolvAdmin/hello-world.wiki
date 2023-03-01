``` mermaid

flowchart TD

User["Premium Member\n[Person]\n\nA user of the website who has\npurchased a subscription"]
WA["Web Application\n[.NET Core MVC Application]\n\nAllows members to view and review titles\nfrom a web browser. Also exposes\nan API for the mobile app."]
MA["Mobile Application\n[Xamarin Application]\n\nAllows members to vie and review\ntitles from their mobile devices"]

User -- "Views titles, searches titles\nand reviews titles using\n[HTTPS]" --> WA
User -- "Views titles, searches titles \n and reviews titles using \n [HTTPS]" --> MA

classDef container fill:#1168bd,stroke:#0b4884,color:#fff
classDef person fill:#08427b,stroke:#052e56,color:#fff

class User person
class WA,MA container

```

``` mermaid

flowchart TD

User["Premium Member\n[Person]\n\nA user of the website who has\npurchased a subscription"]
WA["Web Application\n[.NET Core MVC Application]\n\nAllows members to view and review titles\nfrom a web browser. Also exposes\nan API for the mobile app."]
MA["Mobile Application\n[Xamarin Application]\n\nAllows members to vie and review\ntitles from their mobile devices"]
R[("In-Memory Cache \n [Redis] \n\n Titles and their reviews \n are cached")]

User -- "Views titles, searches titles\nand reviews titles using\n[HTTPS]" --> WA
User -- "Views titles, searches titles \n and reviews titles using \n [HTTPS]" --> MA

subgraph listing-service [Listing Service]
  MA -- "Makes API calls to\n[HTTPS]" --> WA
  WA -- "Reads and writed to \n[Redis Serialization Protocol]" --> R
end

classDef container fill:#1168bd,stroke:#0b4884,color:#fff
classDef person fill:#08427b,stroke:#052e56,color:#fff

class User person
class WA,MA,R container

style listing-service fill:none,stroke:#ccc,stroke-width:2px
style listing-service color:#fff,stroke-dasharray: 5 5



```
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
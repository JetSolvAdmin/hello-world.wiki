``` mermaid

---
title: "Listing Service C4 Model: Component Diagram"
---
flowchart TD

classDef container fill:#1168bd, stroke:#0b4884, color:#fff
classDef externalSystem fill:#666, stroke:#0b4884, color:#fff
classDef component fill:#85bbf0, stroke:#5d82a8, color:#000

Browser["Browser \n[Web Browser] \n\nUsed by a user to browse \nthe website"]

MA["Application \n[Xamarin Application] \n\nAllows members to view and review \ntitles from their mobile devices"]
R["In-Memory Cache \n[Redis] \n\nTitles and their reviews \nare cached"]
K["Message Broker \n[Kafka] \n\nImportant domain events \nare published to Kafka"]

TS["Title Service \n[Software System] \n\nProvides an API to retrieve \ntitle information"]
RS["Review Service \n[Software System] \n\nProvides an API to retrieve \nand submit reviews"]
SS["Search Service \n[Software System] \n\nProvides an API to search\nfor titles"]

TCont["Title Controller \n[ASP.NET MVC Controller] \n\nAllows users to view details \nabout titles"]
SCont["Search Controller \n[ASP.NET MVC Controller] \n\nAllows users to search \nfor titles"]
RCont["Review Controller \n[ASP.NET MVC Controller] \n\nAllows users to read and \nwrite reviews"]

TComp["Title Component \n[ASP.NET Namespace] \nProvides information on titles, \nretrieves information from the title \nservice and caches titles"]
SComp["Search Component \n[ASP.NET Namespace] \nSearches titles using the \nsearch service"]
RComp["Review Component \n[ASP.NET Namespace] \nProvides review information, \nsubmits new reviews \nand publishes domain events"]

Browser -- "Submits requests to\n[HTTPS]" ---> TCont
MA -- "Submits requests to\n[HTTPS]" ---> TCont

MA -- "Submits requests to\n[HTTPS]" ---> SCont
Browser -- "Submits requests to\n[HTTPS]" ---> SCont

MA -- "Submits requests to\n[HTTPS]" ---> RCont
Browser -- "Submits requests to\n[HTTPS]" ---> RCont

subgraph listing-service[Listing Service]
  TCont ---> TComp
  RCont ---> TComp
  RCont ---> RComp
  SCont ---> SComp
end

TComp ---> TS
TComp ---> R

RComp ---> R
RComp ---> K
RComp ---> RS

SComp ---> SS

class MA,R container
class SS,RS,TS,K,Browser externalSystem
class RComp,SComp,TComp,RCont,SCont,TCont component

style listing-service fill:none, stroke:#ccc, stroke-width:2px, color:#fff, stroke-dasharray:5 5


```

Components within the container are defined with a pale blue, to differentiate them from other components.
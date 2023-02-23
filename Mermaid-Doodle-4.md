"Pick a system you know you need to build for your project"


``` mermaid

flowchart TD

  User["Accountant\n[Person]\n\nEnd user of Investran"]

  AM["Accounting Module\n[Software System]\n\nWindows desktop app for\naccounting entries"]
  RW["Report Wizard\n[Software System]\n\nWindows desktop app for\nreport generation"]
  CRM["Investran Web Site\n[Software System]\n\nWeb site providing services\nincluding CRM, DIU, etc."]

  User -- Opens and runs --> AM
  User -- Opens and runs --> RW
  User -- Browses to --> CRM


```
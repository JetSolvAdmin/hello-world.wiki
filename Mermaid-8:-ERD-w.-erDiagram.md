``` mermaid

erDiagram
    TITLE {
        int title_id
        string name
        datetime release_date
    }

```

``` mermaid

erDiagram
    TITLE {
        int title_id
        int type_id
        string name
        datetime release_date
    }

    TITLE_TYPE {
        int type_id
        string type
    }

    TITLE }|--|| TITLE_TYPE: has

```

``` mermaid

erDiagram
    TITLE {
        int title_id
        int type_id
        string name
        datetime release_date
    }

    TITLE_TYPE {
        int type_id
        string type
    }

    GENRE {
        int genre_id PK
        string type
    }

    TITLE_GENRE {
        int title_id
        int genre_id
    }

    TITLE }|--|| TITLE_TYPE: has
    TITLE ||--o{ TITLE_GENRE: "belongs to"
    TITLE_GENRE }o--|| GENRE: references

```
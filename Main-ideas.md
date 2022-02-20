# Main ideas

- abstract kat for each data source
- concrete kat for each way of representing the data
  - examples:
    - neo4j
    - sql
    - dataframe
    - numpy array
    - python object
    - dictionary
    - json
- central repo of available kats and funktors
- universal representation for abstract kats (schema)
- maximize extensibility and interoperability
  - plugins for defining your own kat out of a database framework, programming language, or whatever.

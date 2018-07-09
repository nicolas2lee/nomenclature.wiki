* Avoid @Autowired or inject by field
https://stackoverflow.com/questions/39890849/what-exactly-is-field-injection-and-how-to-avoid-it

* Use provider instead of inject directly for bean with scope prototype

* Perfer @Resource than @Qualifier for filtering bean by name

* Use atomikos with spring boot for transcation manangement (like: two phase commit)
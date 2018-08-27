**Work in progress**

When executing a domain behaviour on an aggregate root domain entity inside a database transaction, it is always a good idea to keep the transaction small and short. Some processing does not have to be necessarily part of the transaction, and can be done later (e.g. audit, sending email, etc). CoreDdd supports domain events to defer some processing to a later time.
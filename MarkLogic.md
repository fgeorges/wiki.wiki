Some interesting links and notes about MarkLogic.  See also the page
[NoSQL](NoSQL).

## Logs and audit

- [Log Files](https://docs.marklogic.com/guide/admin/logfiles)
- [Auditing Events](https://docs.marklogic.com/guide/admin/auditing)
- [How to use diagnostic trace events](https://help.marklogic.com/Default/knowledgebase/article/View/46/19/how-to-use-diagnostic-trace-events)
- [Diagnostics](http://localhost:8001/diagnostics-admin.xqy) in the admin console (go to Groups > group_name > Diagnostics)

There is no comprehensive list of trace events, but the module `diagnostics-admin-map.xqy` in a MarkLogic installation contains a mapping into groups of some of them.  It is de-facto the list of existing event groups (but not of all existing events).

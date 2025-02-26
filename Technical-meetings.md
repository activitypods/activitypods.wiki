# ActivityPods Meetings

## 26/02/2024
- [name=Laurin]
- [name=Seb]
- [name=Sylvain]

​
APods 3.0

- React admin return LDO (1800)
- backend ldo (1200)
- shape validation (600)
- library for commonly used shapes (900)
- Filter LDP containers and AS containers (1500) https://github.com/assemblee-virtuelle/semapps/issues/1251

Mastopod

- Graphql-style: Improve internal data consistency and typing (900): https://github.com/activitypods/mastopod/issues/28 (Jackson)
- frontend shape validation / activities filtering (1500) https://github.com/activitypods/mastopod/issues/2

- Validation - data consistency (read/write)
- Use LDO to have an experience similar to ORMs
- Improve DX
- Filtering

### Conclusion

Implement filtering through SHACL validation in the useCollection hook
SHACL shapes are served as static files. Use linkML to generate SHACL shapes.


https://shacl-play.sparna.fr/play/sparql
https://linkml.io/linkml/generators/shacl.html
https://github.com/activitypods/activitypods-ontology
https://github.com/zazuko/rdf-validate-shacl

## 17/12/2024 Sylvain, Laurin & Seb

* Discussed Sylvain's issues with mastopod and the state/cache loop of hell
    * Decided to let go for now as data are displayed in the main scenario
    * Sylvain will describe all issues in a pad and ventilate them as real issues in the proper github repos

* Discussed the fact that there is no clear mechanism to update permissions on a solid resources via activitypub
    * When an `activity` is posted in the `outbox` it usually contains an `object` (a `resource`) and has `recipients` (at least `as:Public`). ActivityPods conveniently grants the `rights` (webACLs or WAC) to read the `resource` in the POD to all `recipients` of the activity, but this is only a shorthand and not a complete mechanism. For instance there is no way to revoke read right to a specific user afterwards.
    * This convenient update of `rights` to the resource has unwanted effect if the `resource` is later the `object` of a new `activity` with another list of recipients : [rights are being revoked for the recipients of the previous activitiy that are not recipients of the new one](https://github.com/assemblee-virtuelle/semapps/issues/1336)
    * Seb proposes to add an Authorization activity type that would allow to explicitely change ACLs on a resource.

* Discussed Laurin'swork with the capabilities in order for them to replace the use of `Announces` in sharing ressources scenarios.

* Some litterature on masto pod (WIP and still in french) :
    * https://docs.google.com/document/d/1_7Zjz7sqOkytfhfNqnd2tRrMSLTbhlDfMKN4MyZsmws/edit?tab=t.0#heading=h.42okpuz5i4l7

## 19/12/2024 Core team

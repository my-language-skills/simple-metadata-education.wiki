## General
This category groups the general information that describes this learning object as a whole.

| Cod  | Field             | LOM              | LRMI    | Schema   | DC
| ---- | ----------------- | ---------------- | ------- | -------- | --
| 110 | Identifier        | identifier       | NA      | NA       | NA
| 111 |  └Catalog         | catalog          | --      | --       | --
| 112 |  └Entry           | entry            | --      | --       | DC.identifier
| 120 | Title             | title            | --      | title    | DC.title
| 130 | Language          | language         | --      | language | DC.language
| 140 | Description       | description      | --      | --       | DC.description
| 150 | Keyword           | keyword          | --      | topic??  | DC.subject (ARTICLESECTION SCHEMA)
| 160 | Coverage          | coverage         | --      | --       | DC.coverage
| 170 | Structure         | structure        | --      | --       | --
| 180 | Aggregation Level | aggregationLevel | --      | --       | --

## Life Cycle
This category describes the history and current state of this learning object and those entities that have affected this learning object during its evolution.

| Cod  | Field       | LOM        | LRMI    | Schema.org | DC
| ---- | ----------- | ---------- | ------- | ---------- | --
| 2100 | Version     | version    | --      | --         | --
| 2200 | Status      | status     | --      | --         | --
| 2301 | Contribute  | contribute | NA      | NA         | NA
| 2311 |  └Role      | role       | --      | --         | --
| 2321 |  └Entity    | entity     | --      | creator   ?? publisher ?? | DC.contributor, DC.creator, DC.publisher
| 2331 |  └Date      | date       | --      | created??  | DC.date??
| 2302 | Contribute  | contribute | NA      | NA         | NA
| 2312 |  └Role      | role       | --      | --         | --
| 2322 |  └Entity    | entity     | --      | creator   ?? publisher ?? | DC.contributor, DC.creator, DC.publisher
| 2332 |  └Date      | date       | --      | created??  | DC.date??

## Meta-Metadata
This category describes this metadata record itself.
This category describes how the metadata instance can be identified, who created this metadata instance, how, when, and with what references.

| Cod | Field           | LOM            | LRMI | Schema.org | DC
| --- | --------------- | -------------- | ---- | ---------- | --
| G01 | Identifier      | identifier     | NA   | NA         | NA
| G02 |  └Catalog       | catalog        | --   | --         | --
| G03 |  └Entry         | entry          | --   | --         | --
| G04 | Contribute      | contribute     | NA   | NA         | NA
| G05 |  └Role          | role           | --   | --         | --
| G06 |  └entity        | entity         | --   | --         | --
| G07 |  └Date          | date           | --   | --         | --
| G08 | Metadata Schema | metadataSchema | --   | --         | --
| G09 | Language        | language       | --   | --         | --

## Technical
This category describes the technical requirements and characteristics of this learning object.

| Cod | Field                       | LOM                       | LRMI | Schema.org | DC
| --- | --------------------------- | ------------------------- | ---- | ---------- | --
| G01 | Format                      | format                    | --   | --         | DC.format
| G02 | Size                        | size                      | --   | --         | --
| G03 | Location                    | location                  | --   | --         | --
| G04 | Requirement                 | requirement               | NA   | NA         | NA
| G05 |  └OrComposite               | orComposite               | NA   | NA         | NA
| G06 |    └Type                    | type                      | --   | --         | --
| G07 |    └Name                    | name                      | --   | --         | --
| G08 |    └Minimum Version         | minimumVersion            | --   | --         | --
| G09 |    └Maximum Version         | maximumVersion            | --   | --         | --
| G10 | Installation Remarks        | installationRemarks       | --   | --         | --
| G11 | Other Platform Requirements | otherPlatformRequirements | --   | --         | --
| G12 | Duration                    | duration                  | --   | --         | --

## Educational

| Cod | Field                  | LOM                  | LRMI                 | Schema.org | DC
| --- | ---------------------- | -------------------- | -------------------- | ---------- | --
| G01 | Interactivity Type     | interactivityType    | interactivityType    | --         | --
| G02 | Learning Resource Type | learningResourceType | learningResourceType | --         | DC.type
| G03 | Interactivity Level    | interactivityLevel   | --                   | --         | --
| G04 | Semantic Density       | semanticDensity      | --                   | --         | --
| G05 | Intended End User Role | intendedEndUserRole  | EducationalAudience  | --         | --
| G06 | Context                | context              | educationalUse       | --         | --
| G07 | Typical Age Range      | typicalAgeRange      | typicalAgeRange      | --         | --
| G08 | Difficulty             | difficulty           | --                   | --         | --
| G09 | Typical Learning Time  | typicalLearningTime  | timeRequired         | --         | --
| G10 | Description            | description          | --                   | --         | --
| G11 | Language               | language             | --                   | --         | --
| G12 | Cognitive Process      | cognitiveProcess (ES)| --                   | --         | --

## Rights
This category describes the intellectual property rights and conditions of use for this learning object.

| Cod | Field                            | LOM                           | LRMI         | Schema.org | DC
| --- | -------------------------------- | ----------------------------- | ------------ | ---------- | --
| G01 | Cost                             | cost                          | --           | --         | --
| G02 | Copyright and Other Restrictions | copyrightAndOtherRestrictions | --           | --         | --
| G03 | Description                      | description                   | useRightsUrl | --         | DC.rights
| G04 | Access                           | access (ES)                   | NA           | NA         | NA
| G05 |  └Access Type                    | accessType (ES)               | --           | --         | --
| G06 |  └Description                    | description (ES)              | --           | --         | --

## Relation
This category defines the relationship between this learning object and other learning objects, if any.

| Cod | Field         | LOM         | LRMI         | Schema.org | DC
| --- | ------------- | ----------- | ------------ | ---------- | --
| G01 | Kind          | kind        | --           | --         | DC.*relation*
| G02 | Resource      | resource    | isBasedOnUrl | --         | DC.source
| G03 |  └Identifier  | identifier  | --           | --         | --
| G04 |    └Catalog   | catalog     | --           | --         | --
| G05 |    └Entry     | entry       | --           | --         | --
| G06 |  └Description | description | --           | --         | --

## Annotation
This category provides comments on the educational use of this learning object, and information on when and by whom the comments were created.

| Cod | Field       | LOM         | LRMI | Schema.org | DC
| --- | ----------- | ----------- | ---- | ---------- | --
| G01 | Entity      | entity      | --   | --         | --
| G02 | Date        | date        | --   | --         | --
| G03 | Description | description | --   | --         | --


## Classification
This category describes where this learning object falls within a particular classification system.

| Cod | Field       | LOM         | LRMI                   | Schema.org      | DC
| --- | ----------- | ----------- | ---------------------- | --------------- | --
| G01 | Purpose     | purpose     | --                     | --              | --
| --- | Taxon Path  | taxonpath   | educationalAlignment   | AlignmentObject | NA
| G03 |  └Source    | source      | --                     | --              | --
| G04 |  └Taxon     | taxon       | NA                     | NA              | NA
| G05 |    └Id      | id          | --                     | --              | --
| G06 |    └Entry   | entry       | --                     | --              | --
| G07 | Description | description | --                     | --              | --
| G08 | Keyword     | keyword     | --                     | --              | --


== lrmi ==

    AlignmentObject
     └alignmentType
     └educationalFramework
     └targetDescription
     └targetName
     └targetUrl

    EducationalAudience
     └educationalRole

     OLD: intendedEndUserRole

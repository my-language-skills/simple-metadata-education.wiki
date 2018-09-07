## General
This category groups the general information that describes this learning object as a whole.

| Cod | Field             | LOM              | LRMI    | Schema   | DC
| --- | ----------------- | ---------------- | ------- | -------- | --
| G01 | Identifier        | --               | NA      | NA       | NA
| G02 |  └Catalog         | catalog          | NA      | NA       | NA
| G03 |  └Entry           | entry            | NA      | NA       | DC.identifier
| G04 | Title             | title            | NA      | title    | DC.title
| G05 | Language          | language         | NA      | language | DC.language
| G06 | Description       | description      | NA      | NA       | DC.description
| G07 | Keyword           | keyword          | NA      | topic??  | DC.subject (ARTICLESECTION SCHEMA)
| G08 | Coverage          | coverage         | NA      | NA       | DC.coverage
| G09 | Structure         | structure        | NA      | NA       | NA
| G10 | Aggregation Level | aggregationLevel | NA      | NA       | NA

## Life Cycle
This category describes the history and current state of this learning object and those entities that have affected this learning object during its evolution.

| Cod | Field       | LOM     | LRMI    | Schema.org | DC
| --- | ----------- | ------- | ------- | ---------- | --
| G01 | Version     | version | NA      | NA         | NA
| G02 | Status      | status  | NA      | NA         | NA
| G03 | Contribute  | --      | NA      | NA         | NA
| G04 |  └Role      | role    | NA      | NA         | NA
| G05 |  └Entity    | entity  | NA      | creator   ?? publisher ?? | DC.contributor, DC.creator, DC.publisher
| G06 |  └Date      | date    | NA      | created??  | DC.date??

## Meta-Metadata
This category describes this metadata record itself.
This category describes how the metadata instance can be identified, who created this metadata instance, how, when, and with what references.

| Cod | Field           | LOM            | LRMI | Schema.org | DC
| --- | --------------- | -------------- | ---- | ---------- | --
| G01 | Identifier      | --             | NA   | NA         | NA
| G02 |  └Catalog       | catalog        | NA   | NA         | NA
| G03 |  └Entry         | entry          | NA   | NA         | NA
| G04 | Contribute      | --             | NA   | NA         | NA
| G05 |  └Role          | role           | NA   | NA         | NA
| G06 |  └entity        | entity         | NA   | NA         | NA
| G07 |  └Date          | date           | NA   | NA         | NA
| G08 | Metadata Schema | metadataSchema | NA   | NA         | NA
| G09 | Language        | language       | NA   | NA         | NA

## Technical
This category describes the technical requirements and characteristics of this learning object.

| Cod | Field                       | LOM                       | LRMI | Schema.org | DC
| --- | --------------------------- | ------------------------- | ---- | ---------- | --
| G01 | Format                      | format                    | NA   | NA         | DC.format
| G02 | Size                        | size                      | NA   | NA         | NA
| G03 | Location                    | location                  | NA   | NA         | NA
| G04 | Requirement                 | --                        | NA   | NA         | NA
| G05 |  └OrComposite               | --                        | NA   | NA         | NA
| G06 |    └Type                    | type                      | NA   | NA         | NA
| G07 |    └Name                    | name                      | NA   | NA         | NA
| G08 |    └Minimum Version         | minimumVersion            | NA   | NA         | NA
| G09 |    └Maximum Version         | maximumVersion            | NA   | NA         | NA
| G10 | Installation Remarks        | installationRemarks       | NA   | NA         | NA
| G11 | Other Platform Requirements | otherPlatformRequirements | NA   | NA         | NA
| G12 | Duration                    | duration                  | NA   | NA         | NA

## Educational

| Cod | Field                  | LOM                  | LRMI                 | Schema.org | DC
| --- | ---------------------- | -------------------- | -------------------- | ---------- | --
| G01 | Interactivity Type     | interactivityType    | interactivityType    | NA         | NA
| G02 | Learning Resource Type | learningResourceType | learningResourceType | NA         | DC.type
| G03 | Interactivity Level    | interactivityLevel   | NA                   | NA         | NA
| G04 | Semantic Density       | semanticDensity      | NA                   | NA         | NA
| G05 | Intended End User Role | intendedEndUserRole  | EducationalAudience  | NA         | NA
| G06 | Context                | context              | educationalUse       | NA         | NA
| G07 | Typical Age Range      | typicalAgeRange      | typicalAgeRange      | NA         | NA
| G08 | Difficulty             | difficulty           | NA                   | NA         | NA
| G09 | Typical Learning Time  | typicalLearningTime  | timeRequired         | NA         | NA
| G10 | Description            | description          | NA                   | NA         | NA
| G11 | Language               | language             | NA                   | NA         | NA
| G12 | Cognitive Process      | cognitiveProcess (ES)| NA                   | NA         | NA

## Rights
This category describes the intellectual property rights and conditions of use for this learning object.

| Cod | Field                            | LOM                           | LRMI         | Schema.org | DC
| --- | -------------------------------- | ----------------------------- | ------------ | ---------- | --
| G01 | Cost                             | cost                          | NA           | NA         | NA
| G02 | Copyright and Other Restrictions | copyrightAndOtherRestrictions | NA           | NA         | NA
| G03 | Description                      | description                   | useRightsUrl | NA         | DC.rights
| G04 | Access                           | access (ES)                   | NA           | NA         | NA
| G05 |  └Access Type                    | accessType (ES)               | NA           | NA         | NA
| G06 |  └Description                    | description (ES)              | NA           | NA         | NA

## Relation
This category defines the relationship between this learning object and other learning objects, if any.

| Cod | Field         | LOM         | LRMI         | Schema.org | DC
| --- | ------------- | ----------- | ------------ | ---------- | --
| G01 | Kind          | kind        | NA           | NA         | DC.*relation*
| G02 | Resource      | NA          | isBasedOnUrl | NA         | DC.source (Kind is is based on)
| G03 |  └Identifier  | --          | NA           | NA         | NA
| G04 |    └Catalog   | catalog     | NA           | NA         | NA
| G05 |    └Entry     | entry       | NA           | NA         | NA
| G06 |  └Description | description | NA           | NA         | NA

## Annotation
This category provides comments on the educational use of this learning object, and information on when and by whom the comments were created.

| Cod | Field       | LOM         | LRMI | Schema.org | DC
| --- | ----------- | ----------- | ---- | ---------- | --
| G01 | Entity      | entity      | NA   | NA         | NA
| G02 | Date        | date        | NA   | NA         | NA
| G03 | Description | description | NA   | NA         | NA


## Classification
This category describes where this learning object falls within a particular classification system.

| Cod | Field       | LOM         | LRMI                   | Schema.org | DC
| --- | ----------- | ----------- | ---------------------- | ---------- | --
| G01 | Purpose     | purpose     | NA                     | NA         | NA
| G02 | Taxon Path  | --          | educationalAlignment   | NA         | NA
| G03 |  └Source    | source      | NA                     | NA         | NA
| G04 |  └Taxon     | --          | NA                     | NA         | NA
| G05 |    └Id      | id          | NA                     | NA         | NA
| G06 |    └Entry   | entry       | NA                     | NA         | NA
| G07 | Description | description | NA                     | NA         | NA
| G08 | Keyword     | keyword     | NA                     | NA         | NA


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

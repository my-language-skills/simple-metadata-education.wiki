
## General
This category groups the general information that describes this learning object as a whole.

| Field             | Definitions | Values
| ----------------- | ----------- | ------
| Identifier        | Provide a name for the identification scheme and a unique value to identify the learning resource. | --
|  └Catalog         | Use the common abbreviation or the standard name for the identification scheme that is used to reference the learning resource. | URI, ISBN, ISSN.
|  └Entry           | Provide the actual value of the URN or identifier as derived from any specified identification scheme. | --
| Title             | Name given to this learning object.  | --
| Language          | Language or languages used within this learning object to communicate to the intended user. | ISO 639
| Description       | Provide a neutral and concise yet thorough description of the learning resource. | --
| Keyword           | Use the most specific terms that are descriptive of the subject covered by the learning resource. Use a separate keyword element for each term or phrase, avoiding lengthy phrases. | --
| Coverage          | Indicate the time period, areas, regions, and/or jurisdictions covered by the content of the resource.  | --
| Structure         | Indicate the way in which the learning resource is logically related to other resources to form an aggregate or composite resource. | atomic, collection, networked, hierarchical, linear
| Aggregation Level | Indicate the number of times that the learning resource or its component parts can be decomposed into still smaller components.  | 1, 2, 3, 4

**Catalog** Vocabulary Recommendations
* **URI Uniform Resource Identifier**: A character string used to identify a resource (such as a file) from anywhere on the
Internet by type and location (URL).
* **ISBN International Standard Book Number**: The ISBN is a ten-digit number that is used to identify books and similar
publications.
* **ISSN International Standard Serial Number**: The ISSN is an eight-digit number that identifies periodical publications, including
electronic serials.

**Structure** Vocabulary Recommendations
* **atomic**: Any resource that is a raw media file or fragment, or corresponds with a level-1 resource as defined under Aggregation Level.
* **collection**: Any set of resources with no established relationships or defined links between them.
* **networked**: Any set of resources that are interrelated in a manner that is neither clearly hierarchical nor linear, or where relationships exist but are not clearly or consistently specified.
* **hierarchical**: Any set of resources that are interrelated with a logical tree structure, or which can be
decomposed into resources that are themselves aggregate in nature.
* **linear**: Any set of resources that are interrelated as a single sequence.

**Aggregation Level**  Vocabulary Recommendations
* **1 (raw media data or fragments)** This value refers to any resource that cannot be further and easily decomposed into component resources. This level of granularity corresponds to the Asset category in the SCORM (1.3) Content Aggregation Model.
* **2 (a collection of level-1 learning objects)** This value includes Zip and other packages that can be accessed as individual files, where those files together form a single aggregate resource. It also includes a single Web page (or HTML file) that might incorporate one or more images. This level of granularity corresponds with, but is not limited to the SCO (Shareable Content Object) category in the SCORM (1.2) Content Aggregation Model.
* **3 (a collection of level-2 learning objects)** This value refers to resources that can be decomposed into two or more resources that are themselves collections of raw data or fragments. This level of aggregation would include a set of Web pages (or a Website), where one or more of those Web pages incorporates images or other resources.
Although the LOM provides the example of a course as corresponding to this level of aggregation, it is conceivable that a course may, in practice, consist of several third-level aggregations. This level of granularity corresponds, but is not limited, to the Content Aggregation category in the SCORM (1.3) Content Aggregation Model.
* **4 (the largest level of granularity)** This value simply refers to any resource that incorporates more than two levels of combination or aggregation. In this case, a level-4 resource would be a combination of other resources that are themselves not entirely decomposable into raw media fragments. A level-4 resource can also be a collection of other level-4 resources. These aggregations of multiple aggregate objects may compose, but are not limited to, courses or certificate
programs.

## Life Cycle
This category describes the history and current state of this learning object and those entities that have affected this learning object during its evolution.

| Field       | Definitions |  |
| ----------- | ----------- |  |
| Version     | Version.    | --
| Status      | The completion status or condition of this learning object. | draft, final, revised, unavailable
| Contribute  | Those entities (i.e., people, organizations) that have contributed to the state of this learning object during its life cycle (e.g., creation, edits, publication).  | --
|  └Role      | Kind of contribution. | (author, publisher; initiator, terminator; validator; editor; graphical designer; technical implementer; content provider; technical validator; educational validator, script writer, instructional designer, subject matter expert)
|  └Entity    | The identification of and information about entities contributing to this learning object. | --
|  └Date      | The date of the contribution. | --

**Status** Vocabulary Recommendations
* **draft**: According to the Oxford English Dictionary (1989), a draft is a "rough form of a writing or document" (OED).
* **final**: This value "mark[s] the last stage of a process" (OED).
* **revised**: This value refers to a learning resource that has been "corrected" or "amended" (OED).
* **unavailable**: This value is used when the learning resource is "not available" (OED). It may be useful for indicating those records not to be included in search results, or for records describing resources that are only temporarily unavailable.

**Role** Vocabulary Recommendations
* **author**: The author is an entity primarily responsible for making the content of the resource. An author can be a person, institution, group, or other entity. "The person who originates or gives existence to anything" (OED).
* **publisher**: The individual or organization responsible for making the resource available in its present form, such as a publishing house, a university department, or a corporate entity. "One who publishes or makes something public" (OED).
* **unknown**: Use this term for any named individual or organization whose contribution or role you are unsure of.
* **initiator**: The initiator is the person, institution, or funding agency responsible for originally causing the development process. If the initiator is the same entity as the author, simply list once as the author. "One who or that which initiates" (OED).
* **terminator** is the person or entity responsible for intentionally removing access to the resource. "One who or that which terminates" (OED).
* **validator** The validator is the person or entity responsible for confirming the overall integrity of the resource. "One who or that which confirms the validity of something" (OED).
* **editor** The editor is the person or entity responsible for the revision of the resource for the purposes of publication or public presentation. This role seems closest to the work currently undertaken by those responsible for digitizing and repurposing analog and other resources. Because digitizers and repurposers will be making decisions of an editorial nature (e.g., colour depth, size, sampling rates), and because the LOM provides no specific value for this role, CanCore recommends that they be listed as editors. May compile the work of multiple authors, or enforce common style and usage practices. "One who prepares the literary work of another person or number of persons for publication, by selecting, revising, and arranging the material; also, one who prepares an edition of any literary work; one who cuts and edits a film" (OED).
* **graphical designer**: The graphical designer is the specialist or entity responsible for the construction of the visual elements of a resource. Usually works with a team that includes the roles of instructional designer(s), content provider(s), etc.
* **technical implementer**: The technical implementer is the specialist or entity using specialized software or equipment in the development of a resource, or for technical support. Usually works with a team that typically includes the roles of instructional designer(s), content provider(s), etc.
* **content provider**: The content provider is a person or entity that is secondarily responsible for the content of the resource. This can be an aggregator. It can also be an original creator, the content of whose resource has been used in part in the resource or has been significantly changed in being aggregated, repurposed, or digitized. In the context of an instructional design team, the content provider may be the subject matter expert, qualified to provide information about content used in the development process.
* **technical validator** The technical validator is the person or entity responsible for confirming the technical integrity of the resource.
* **educational validator** The educational validator is the person or entity responsible for confirming the educational integrity of the resource.
* **script writer** The script writer is the person or entity responsible for the creation of a text read or performed in an audio, video, and/or interactive learning resource. Usually works with a team that includes the roles of instructional designer(s), content provider(s), etc. Use the author value if the script writer is primarily responsible for the content of the resource as a whole.
* **instructional designer**: The instructional designer is the specialist or entity responsible for applying research-based principles to the design of instruction. Usually plays a consultative role in a team that typically includes the roles of graphical designer(s), content provider(s), etc.
* **subject matter expert**: The subject matter expert is the person qualified to provide information about content used in the development process. In the context of an instructional design team, the content provider may be the subject matter expert.

(Entity: (future) It may be best to insert vCard encoding into a LOM XML record as a "CDATA section")
## Meta-Metadata
This category describes this metadata record itself.
This category describes how the metadata instance can be identified, who created this metadata instance, how, when, and with what references.

| Field           | Definitions | --
| --------------- | ----------- | --
| Identifier      | A globally unique label that identifies this metadata record. | --
|  └Catalog       | The name or designator of the identification or cataloging scheme for this entry. A namespace scheme. | --
|  └Entry         | The value of the identifier within the identification or cataloging scheme that designates or identifies this metadata record. | --
| Contribute      | Those entities (i.e., people, organizations) that have affected the state of this metadata during its life cycle (e.g., creation, validation). | creator, validator
|  └Role          | Kind of contribution. | creator, validator
|  └entity        | The identification of and information about entities (i.e., people, organizations) contributing to this metadata. The entities shall be ordered as most relevant first. | --
|  └Date          | The date of the contribution. | --
| Metadata Schema | The name and version of the authoritative specification used to create this metadata instance. | *Automatic values*
| Language        | Language of this metadata instance. | ISO 639

**Role** Vocabulary Recommendations
* **creator**: "One who, or that which, creates or gives origin to" (OED). A creator is the entity (person, organization, or indexing system) primarily responsible for making the content of the metadata record. A creator can be a person, institution, group, or other entity (including automated indexing systems).
* **validator**: "One who or that which confirms the validity of something" (OED). The entity that is primarily responsible for ensuring the syntactic and semantic integrity of the metadata record according to the rules and recommendations of metadata schemas and quality control mechanisms. A validator can be a person, system, institution, or other entity. If parsing software is identified, the validator is the entity responsible for the software that performs the validation.

## Technical
This category describes the technical requirements and characteristics of this learning object.

| Field               | Definitions | --
| ------------------- | ----------- | --
| Format              | Technical datatype(s) of (all the components of) this learning object. | application, audio, font, example, image, message, model, multipart, text, video
| Size                | The size of the digital learning object in bytes (octets). | *Automatic values*
| Location            | Provide the Web address, | *Automatic values*
| Requirement         | This element can be used to create formalized, machinereadable statements to describe the software needed for a learning resource. | --
|  └OrComposite       | If a learning resource can be used with different browsers or operating systems, repeat this element to indicate the available options.
|    └Type            | The technology required to use this learning object, e.g., hardware, software, network. | browser
|    └Name            | Name of the required technology to use this learning object. | Microsoft Edge, Firefox, Google Chrome , Safari, Vivaldi, Opera, Brave
|    └Minimum Version | Lowest possible version of the required technology to use this learning object. | --
|    └Maximum Version | Highest possible version of the required technology to use this learning object. | --
| Installation Remarks        | Description of how to install this learning object. | --
| Other Platform Requirements | Information about other software and hardware requirements. | --
| Duration            | Time a continuous learning object takes when played at intended speed. | --

* **Format** Vocabulary Recommendations
* text/html
* application/pdf
* application/vnd.oasis.opendocument.text (.odt)

## Educational

| Field                  | Definitions
| ---------------------- | -----------
| Interactivity Type     | Predominant mode of learning supported by this learning object. | active, expositive, mixed
| Learning Resource Type | Specific kind of learning object. The most dominant kind shall be first. | exercise, diagram, figure, index, slide, problem statement, lecture, narrative text, table, graph, experiment, simulation, questionnaire, exam, self assessment (Spanish version have much more options)
| Interactivity Level    | The degree of interactivity characterizing this learning object. Interactivity in this context refers to the degree to which the learner can influence the aspect or behavior of the learning object. | very low, low, medium, high, very high
| Semantic Density       | The degree of conciseness of a learning object. The semantic density of a learning object may be estimated in terms of its size, span, or—in the case of self-timed resources such as audio or video— duration. | very low, low, medium, high, very high (NO UTILIZAR)
| Intended End User Role | Principal user(s) for which this learning object was designed, most dominant first. | learner, author, teacher, manager (Spanish version have much more options)
| Context                | The principal environment within which the learning and use of this learning object is intended to take place. | school, higher education, training, other
| Typical Age Range      | Age of the typical intended user. This data element shall refer to developmental age, if that would be different from chronological age. | --
| Difficulty             | How hard it is to work with or through this learning object for the typical intended target audience. | very easy, easy, medium, difficult, very difficult
| Typical Learning Time  | Approximate or typical time it takes to work with or through this learning object for the typical intended target audience. | --
| Description            | Comments on how this learning object is to be used. | --
| Language               | The human language used by the typical intended user of this learning object. | ISO 639
| Cognitive Process      | -- | (Spanish version have options)

**Interactivity Type** Vocabulary Recommendations
* **active**: "Existing in action, working, effective, having practical operation or results" (OED).
* **expositive**: "Tending to set forth or describe in detail; descriptive; serving to explain" (OED).
* **mixed**: "Consisting of different or dissimilar elements or qualities; not of one kind, not pure or simple; composite" (OED).

**Learning Resource Type** Vocabulary Recommendations
* **exercise**:
An exercise is "the use of or method of using; a task prescribed or performed for the sake of attaining proficiency, for training either body or mind, or as an exhibition or test of proficiency or skill" (OED).
Use for any learning resource that is associated with a planned sequence of actions that are not evaluated and not part of a simulation (e.g., critical thinking activity, brainstorming, assignment, tutorial, worksheet.) Note that some alternative or custom vocabularies may classify educational resource types as types of educational activities. In such cases, the LOM value of Exercise may be the closest equivalent value that is available for any and all values from such vocabularies.
* **simulation**:
A simulation is "the technique of imitating the behaviour of some situation or process (whether economic, military, mechanical, etc.) by means of a suitably analogous situation or apparatus" (OED).
* **questionnaire**:
A questionnaire is "a list of questions by which information is sought from a selected group, usually for statistical analysis" (OED).
* **diagram**:
A diagram is "an illustrative figure which, without representing the exact appearance of a resource, gives an outline or general scheme of it, so as to exhibit the shape and relations of its various parts; a set of lines, marks, or tracings which represent symbolically the course or results of any action or process, or the variations which characterize it" (OED).
Use figure as a preferred container term.
* **figure**:
A figure is "the image, likeness, or representation of something material or immaterial" (OED).
Use for any learning resource that consists of or contains visual representation(s) other than text, including photographs, maps, video, animations, and visual hypermedia.
* **graph**:
A graph is "a kind of symbolic diagram (used in Chemistry, Mathematics, etc.) in which a system of connections is expressed by spots or circles, some pairs of which are colligated by one or more lines" (OED).
Use figure as a preferred container term.
* **index**:
An index is "a reference list; an alphabetical list" (OED).
Use for any resource that constitutes a dataset, collection, list of links, references or pointers, or a searchable database (e.g., clearinghouse, search engine, glossary, reference). This value does not include a list of objectives or goals.
* **slide**:
A slide is "a photographic transparency for use in a slide projector" (OED). Use figure as a preferred container term.
* **table**:
A table is "an arrangement in columns and lines…as the multiplication table, tables of weights and measures, a table of logarithms, astronomical tables,
insurance tables, time-tables, etc. " (OED).
* **narrative text**:
A narrative text is "an account or narration; a history, tale, story, recital (of facts, etc.) that is a portion of the contents of a manuscript or printed book, or of a page, which constitutes the original matter, as distinct from the notes or other critical appendages" (OED).
Use for any learning resource that consists of or contains text (including hypertext, and text-based communications), except where that text is a listing (use Index) or serves an evaluative purpose (use Exam).
* **exam**:
An exam is "the process of testing, by questions oral or written, the knowledge or ability of pupils, or of candidates for office, degrees, etc." (OED).
Use for any learning resource whose primary purpose is the evaluation of the user's actions or input (e.g., assessment item, quiz).
* **experiment**:
An experiment is "an action or operation undertaken in order to discover something unknown, to test a hypothesis, or establish or illustrate some known truth" (OED).
Use Exercise as a preferred container term when the learning resource does not specifically correspond to or contain an experiment.
* **problem statement**:
A problem statement is "a written or oral communication setting forth… a difficult or puzzling question proposed for solution" (OED).
Use for any learning resource that helps define instruction (e.g., objectives, outcomes, lesson plan, problem set, syllabus, prerequisites, attractor, curriculum).
* **self-assessment**:
A self-assessment is an "assessment or evaluation of oneself, one's actions or attitudes by oneself" (OED).
Use Exam as a preferred container term.
* **lecture**:
A lecture is "a discourse given before an audience upon a given subject, usually for the purpose of instruction" (OED).
Use the value narrative text instead of lecture if the lecture is in textual form.
Use for any audio or sound recording.

**Interactivity Level** Vocabulary Recommendations
(Examples for different situations)
* for Interactivity Type: Active:
 * Very Low: Test questions formatted for printing.
 * Low: Links provided with instructions for their exploration.
 * Medium: Online multiplechoice exercise providing feedback.
 * High: Dissection simulation with pre- and post-tests.
 * Very High: Immersive simulation for completing prescribed series of steps.

* for Interactivity Type: Active:
 * Very Low: Essay formatted for printing.
 * Low: Video clip with play, pause, and replay controls.
 * Medium: Hypertext in which readers choose ending.
 * High: Dissection simulation without evaluation components.
 * Very High: Immersive environment for exploring remote location.

**Intended End User Role** Vocabulary Recommendations
* **teacher**: A teacher is "one who or that which teaches or instructs; an instructor" (OED).
* **author**: An author is "the person who originates or gives existence to anything" (OED).
* **learner**: A learner is "one who learns or receives instruction" (OED).
* **manager**: A manager is "a person who organizes, directs, or plots something; a person who regulates or deploys resources" (OED). Note that manager can be considered as a broad equivalent for more specific values not included in this listing, such as parent, guardian, or supervisor.

**Context** Vocabulary Recommendations
* **school**: A school is "an establishment in which boys or girls, or both, receive instruction" (OED).
* **higher education** Higher education refers to "education at universities or similar educational establishments, especially to degree level" (OCED).
* **training**: Training refers to "systematic instruction and exercise in some art, profession, or occupation, with a view to proficiency in it" (OED).

## Rights
This category describes the intellectual property rights and conditions of use for this learning object.

| Field                            | Definitions | --
| -------------------------------- | ----------- | --
| Cost                             | Whether use of this learning object requires payment. | Yes, No
| Copyright and Other Restrictions | Whether copyright or other restrictions apply to the use of this learning object. | Yes, No (automatic)
| Description                      | Comments on the conditions of use of this learning object. | C, CC-BY, CC-BY-SA, CC-BY-NC, CC-BY-NC-SA, CC-BY-ND, CC-BY-NC-ND
| Access                           |         | --
|  └Access Type                    |         | universal, non-universal
|  └Description                    |         | --

## Relation
This category defines the relationship between this learning object and other learning objects, if any.

| Field         | Definitions | --
| ------------- | ----------- | --
| Kind          | Nature of the relationship between this learning object and the target learning object, identified by Relation.Resource. | ispartof, haspart, isversionof, hasversion, isformatof, hasformat, references, isreferencedby, isbasedon, isbasisfor, requires, isrequiredby
| Resource      | Provide a name for the identification scheme and a unique value to identify the related resource. | --
|  └Identifier  | Provide a name for the identification scheme and a unique value to identify the related learning resource. | --
|    └Catalog   | The name or designator of the identification or cataloging scheme for this entry. A namespace scheme. | ??
|    └Entry     | The value of the identifier within the identification or cataloging scheme that designates or identifies the target learning object. A namespace-specific string | ??
|  └Description | Description of the target learning object. | --

**Kind** Vocabulary Recommendations
* **isversionof**: The described resource is a version, edition, or adaptation of the referenced resource. Changes in version imply substantive changes in content rather than differences in format.
* **hasversion**: The described resource has a version, edition, or adaptation—namely, the referenced resource.
* **isrequiredby**: The described resource is required by the referenced resource, either physically or logically.
* **requires**: The described resource requires the referenced resource to support its function, delivery, or coherence of content.
* **ispartof**: The described resource is a physical or logical part of the referenced resource.
* **haspart**: The described resource includes the referenced resource either physically or logically.
* **isreferencedby**: The described resource is referenced, cited, or otherwise pointed to by the referenced resource.
* **references**:  The described resource references, cites, or otherwise points to the referenced resource.
* **isformatof**: The described resource is the same intellectual content of the referenced resource, but presented in another format.
* **hasformat**: The described resource pre-existed the referenced resource, which is essentially the same intellectual content presented in another format.
* **isbasedon**: The described resource is derived, in whole or in part, from the referenced resource. (Use this term for any types of revisions, corrections, changes, etc., that are not adequately covered by isversionof or isformatof.)
* **isbasisfor**: The referenced resource is derived, in whole or in part, from the described resource. (Use this term for any types of revisions, corrections, changes, etc., that are not adequately covered by hasversion or hasformat.)

## Annotation
This category provides comments on the educational use of this learning object, and information on when and by whom the comments were created.

| Field       | Definitions | --
| ----------- | ----------- | --
| Entity      | Entity (i.e., people, organizations) that created this annotation. | --
| Date        | Date this annotation was created. | --
| Description | The content of this annotation. | --


## Classification
This category describes where this learning object falls within a particular classification system.

| Field       | Definitions | --
| ----------- | ----------- | --
| Purpose     | The purpose of classifying this learning object. | discipline, idea, prerequisite, educational objective, accessibility restrictions, educational level, skill level, security level, competency
| Taxon Path  | Use this element aggregate to trace the path set out in a structured taxonomy for any given term. | --
|  └Source    | The name of the classification system. | --
|  └Taxon     | Taxon and its sub-elements to indicate a taxon term or the hierarchical series of taxon terms that can be used to describe the learning resource. | --
|    └Id      | The identifier of the taxon, such as a number or letter combination provided by the source of the taxonomy. | --
|    └Entry   | The textual label of the taxon. | --
| Description | Description of the learning object relative to the stated 9.1:Classification. | --
| Keyword     | Keywords and phrases descriptive of the learning object relative to the stated 9.1:Classification. | --


**Purpose** Vocabulary Recommendations
* **discipline**: "A branch of instruction or education; a department of learning or knowledge; a science or art in its educational aspect" (OED). This purpose can be used to classify a resource according to its use by disciplinary departments, faculties, or units in an organization. If this classification purpose is selected, the taxon or classification system employed should be clearly identified using 9.2.1:Source.
Note that CanCore recommends and provides guidance for the use of a simplified version of the Dewey Decimal Classification (DDC) system as a systematic subject description solution. See below, 9.2.1:Source.
* **idea**: "Any product of mental apprehension or activity, existing in the mind as an object of knowledge or thought; an item of knowledge or belief; a thought, conception, notion; a way of thinking" (OED). This purpose can be used to classify resources within a
particular discipline, possibly using a taxonomic system particular to that discipline (e.g., ERIC in education, MESH in medicine). If this classification purpose is selected, the taxon or classification system employed should be clearly identified using 9.2.1:Source.
Note that the classification purpose indicated by this term is associated with "subject classification" in the LOM (9:Classification = DC.Subject when 9.1:Purpose = discipline or idea, according to the DC crosswalk provided in the LOM).
* **prerequisite**: "That which is required beforehand; a condition previously necessary" (OED).
* **educational objective**: "The systematic instruction, schooling or training given to the young in preparation for the work of life; by extension, similar instruction or training obtained in adult age" (OED; definition for "education"). "Of or pertaining to the object or end as the cause of action” (OED; definition for "objective").
* **accessibility restrictions**: "The quality of being accessible, or of admitting approach" (OED; definition for "accessibility"). "A limitation imposed upon a person or thing; a condition or regulation of this nature" (OED; definition for restriction).
Note that in LOM communities, this term is frequently associated with the accommodation of users with special needs or disabilities
* **educational level**: "The systematic instruction, schooling or training given to the young in preparation for the work of life; by extension, similar instruction or training obtained in adult age" (OED; definition for "education"). "A position (on a real or imaginary scale) in respect of amount, intensity, extent, or the like; the relative amount or intensity of any property, attribute, or activity" (OED; definition for "level").
* **skill level**: "An ability to perform a function, acquired or learnt with practice" (OED; see also the definition of "level" provided under "educational level," above.)
* **security level**: "Something which secures or makes safe; a protection, guard, defence" (OED; see also the definition of "level" provided under "educational level," above.)
Note that this term may be used for describing the user permissions or level of access associated with a particular learning resource.
* **competency**: "Sufficiency of qualification; capacity to deal adequately with a subject" (OED).

## Domain Analysis

![Domain Model](images/model.png "Domain Model")

#### Key Domain conditions

* **Patient** - A placeholder which represents the patient. The patient has an assigned id number which in no way relates back to the person, but simply serves to note the current user of the application. This serves only for anonymous data collection.

* **Symptom** - A symptom that manifests in the patient due to the condition. Each symptom has a name, a description, an image, and an icon.

* **Treatment** - A means of treating the condition. Each treatment has a known set of advantages and disadvantages, a title, an icon, an image, and a description.

* **Cause** - A cause of the condition. Each cause has a title, an icon, an image, and a description of the cause.

* **CauseGroup** - A grouping of potential causes of the condition. Each cause group has a title and a collection of related causes.

* **OtherNeed** - This represents other patient needs and is used in the decision making process. It focuses on questions to the patient and the gathering
of additional information they may not have considered relevant until now.

* **Condition** - This represents the overarching mental health issue with which the patient is currently focusing the decision making process on.

* **ConditionLoader** - This class loads a condition and related assets into the app at runtime. This includes loading all the underlying components such
as the condition, its cause groups, treatments, other needs info, and symptoms. Each of these components are provided with their text and image assets as
well.

* **Settings** - A dataholder representing the current settings of the application. This can include whether patient data is collected, whether usage data is collected, and how often such data is uploaded.

## UI Sketches

![UI Mockup](images/ui_mockup.png "UI Mockup")

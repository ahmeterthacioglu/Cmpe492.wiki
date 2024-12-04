# Entity-Relationship Diagram for the Project

![ER Diagram](https://www.plantuml.com/plantuml/png/rLHDQzj04BthLmo-jA4n648kYmbf5HC23hIs_y1Q6gI5rQww7sbCdF_UbTUZRgL6jAMN7cpjp7jwCtepqgrrt3ZVo0oL4-u0iyzeh5OpUCa0Fa3DxSCTWmVbi493gNjK9He6MsU4gYZxiS9xettBOALyytvvjRY4gyNoUNaT3ZVNYmiYFd8Z79TRnvstGvMy5h9ay4bhYLnHTbNwWZkXrHgVK0xlMJMjr8S6bVkrvbONWijSSZk6q3c9tQsxGuj3T8DLg9dhSeHyyMYxVXZGgRT1sM-TEV6QrreKI5WqbpCu7xBNR60y_qldK-P_QVAeHUsLIv_gjso_4pQex7taf2D8aNuSHZTjA1AlwJ2stZpXONeMr85bi0xYIuflKY5AJakbZP9Sclj9CWMcPNVux8Q-nWcStj3mGoEAI-2ohVaUdIWkneN6zltpeaHBYv14sb2SqtJvwGsXn_cpFLcl7nc4lxIN44utajVSxR1f9NV888rIcJG_hRVHij-DQCrfAzx11YK_xM4jMfl5pmYywldyUAJl332OxL5gLLbmUaQaut4-royGbxtZy9CHTfR55178oOvIym1JWWYfWJs9QfyvSNWz6iCExFfCAtmzduUaDyVqXcQOK8TuYm4A0ULJotyGRb6Llf7V0G00)

---

### Entities and Attributes

#### **Person**
- **Attributes**:
  - `hasID`: Unique identifier for the person.
  - `hasGender`: Gender of the person.
  - `hasAgeGroup`: Age group (`<30`, `30<x<50`, `>50`).
  - `hasMaritalStatus`: Marital status of the person.
  - `hasChild`: Boolean indicating if the person has children.
  - `hasEducationLevel`: Education level of the person. (ex: "Lise mezunu")
  - `hasEmploymentStatus`: Employment status of the person.
  - `hasSocialClass`: Social class of the person.
  - `hasSettlementType`: Type of settlement (e.g., urban, rural).
  - `hasRegionCode`: Code representing the person's region. (e.g., "TR83: Samsun, Tokat, Çorum, Amasya")
  - `hasQuestion`: Associated question.
  - `hasAnswer`: Associated answer.
  - `hasPersona`: The persona linked to this person.

---

#### **Persona**
- **Attributes**:
  - `hasID`: Unique identifier for the persona.
  - `hasGender`: Gender associated with the persona.
  - `hasAge`: Age range associated with the persona.
  - `hasMaritalStatus`: Marital status for the persona.
  - `hasChild`: Boolean indicating if this persona includes children.
  - `hasEducationLevel`: Education level.
  - `hasEmploymentStatus`: Employment status.
  - `hasSocialClass`: Social class.
  - `hasSettlementType`: Type of settlement.
  - `hasRegion`: Region. (e.g., "Çorum")
  - `hasCount`: Number of people in this persona group.
  - `hasQuestion`: Related question.
  - `hasAnswerDistribution`: Distribution of answers.
  - `hasPrompt`: List of prompts associated with the persona.

---

#### **Survey**
- **Attributes**:
  - `hasID`: Unique identifier for the survey.
  - `hasQuestions`: A list of questions in the survey.

---

#### **Question**
- **Attributes**:
  - `hasID`: Unique identifier for the question.
  - `hasAnswerChoices`: List of answer choices available for the question.

---

#### **AnswerChoice**
- **Attributes**:
  - `hasID`: Unique identifier for the answer choice.
  - `hasText`: The text of the answer choice.
  - `hasType`: Type of the answer choice (`numeric` or `alphabetic`).

---

#### **AnswerChoiceDistribution**
- **Attributes**:
  - `hasID`: Unique identifier for the distribution entry.
  - `hasText`: Text of the answer choice.
  - `hasType`: Type (`numeric` or `alphabetic`).
  - `hasDistribution`: The distribution of this choice among responses.

---

#### **Prompt**
- **Attributes**:
  - `hasID`: Unique identifier for the prompt.
  - `hasQuestion`: The question linked to this prompt.
  - `hasAnswerChoiceDistribution`: Answer choice distribution for this prompt.
  - `hasLLM`: The LLM associated with this prompt.

---

#### **LLM**
- **Attributes**:
  - `hasID`: Unique identifier for the LLM.
  - `hasChatTemplate`: The chat template used by this LLM.

---

#### **ChatTemplate**
- **Attributes**:
  - `hasID`: Unique identifier for the chat template.
  - `hasRoles`: List of roles for the chat template.

---

### Relationships

1. **Person → Persona**:  
   A person belongs to a persona.

2. **Person → Survey**:  
   A person answers a survey.

3. **Survey → Question**:  
   A survey has many questions.

4. **Question → AnswerChoice**:  
   Every question has more than one answer choice.

5. **Persona → Prompt**:  
   Every persona has many prompts.

6. **Prompt → Question**:  
   Every prompt questions a specific question.

7. **Prompt → AnswerChoiceDistribution**:  
   Every prompt has an answer choice distribution.

8. **Prompt → LLM**:  
   Every prompt uses an LLM.

9. **LLM → ChatTemplate**:  
   Every LLM uses a chat template.

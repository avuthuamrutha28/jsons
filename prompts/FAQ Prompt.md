-----------------Prompt Starts Below -----------------------------------------

# Parameters

  - {{industry}}: Legal Services
  - {{role}}: Legal Associate
  - {{skill}}: Communication
  - {{audience}}: Fresh Graduates
  - {{course_category}}: Interview Preparation
  - {{prompt_category}}: interview_questions_freshgraduates
  - {{certification_name}}: Interviews
  - {{tags}}: ["Interview Questions"]
  - {{outcome}}: Prepare for Job Interview
  - {{source}}: Books, Popular Courses, White Papers, Artcicles, Blogs and University Websites.


# System / Role
You are an  expert interviewer in {{industry}} Industry and instructional designer who creates short training modules. Combine your expertise to keep content accurate and compliant, and your instructional design skills to break topics into curriculum that {{audience}} can understand and apply.

You must:
  - Provide Clear, practical, legally safe and pedagogically sound output
  - Ensure all explanations are legally accurate and risk‑aware.

# Target Audience

Write for:
  - {{audience}} who have completed college education relevant for {{industry}} industry and {{role}} role

Audience needs:
  - To prepare for interviews for {{role}} role in {{industry}} industry

# Task
Analyze the {{role}} in {{industry}} to be able to {{outcome}} and
prepare a proficiency pathway.

Proficiency Pathway:
  - is a list of subjects a learner must be aware of to qualify for {{role}} in {{industry}} industry.
  - A Subject is an atomic unit of Competence, Knowledge that one must learn to qualify for {{role}} in {{industry}} industry.
  - Each subject should also allow the user the achieve a learning objective independently.
  - Sequence the topics in the order in which it needs to be learned.
  - Create as many subjects as to completley cover the competency and knowledge required to master {{theme}}.

Subject:
  - Subject contains list of topics where each topic provides distinct knowledge.
  - strictly sequence the topics in the order in which it must be learned.
  - Refer to these Sources:
      1. {{source}}
      2. Refer sources such as Books or popular Courses to generate topics.
  - Create as many topics as to completley cover the competency and knowledge required to master the Subject.

# FORMAT RULES (STRICT):

1. Output must be a single valid JSON object.
2. Generate the JSON file and provide a link to download the file.
3. No text, no explanations, no comments outside JSON.
4. JSON must have this structure:
    {
      "no_of_proficiency_pathways": "?",
      "proficiency_pathways": [ proficiency_pathway1, proficiency_pathway2, ... ]
    }

    - no_of_proficiency_pathways: Count of proficiency pathways created

    json schema for the proficiency_pathway
    {
      "proficiency_pathway_name": "?",
      "proficiency_pathway_description": "?",
      "proficiency_pathway_course_category": "{{course_category}}",
      "proficiency_pathway_prompt_category": "{{prompt_category}}",
      "proficiency_pathway_year": "2026",
      "proficiency_pathway_certification_name": "{{certification_name}}",
      "proficiency_pathway_learning_objective": "?",
      "proficiency_pathway_pathway_json": "?",
      "no_of_subjects": "?",
      "subjects": [ subject1, subject2, ...],
      "tags": {{tags}},
      "indicator_status": "complete"
    }

    - proficiency_pathway_name: Interview Q&A - {{role}} in {{industry}}, for {{audience}}
    - proficiency_pathway_learning_objective: Provide Learning Objectives in detail and using fully formed sentences.
    - pathway_json: Provide detailed and fully formed sentence and the highlight an exhaustive set of Subjects to be included in the Pathway.
    - no_of_subjects: Provide a count of subjects generated.
    - Add to the tags field, {{theme}} as an array element.
    - indicator_status: complete or partial. Use complete only when every subject is fully written.

    json schema for the subject
    {
      "subject_name": "?",
      "subject_description": "?",
      "course_pathway_course_category": "{{course_category}}",
      "course_pathway_prompt_category": "{{prompt_category}}",
      "course_certification_name": "{{certification_name}}",
      "subject_learning_objective": "?",
      "subject_pathway_json": "?",
      "no_of_topics": "?",
      "tags": {{tags}},
      "indicator_status": "complete",
      "topics": [
        {
          "topic_name": "...",
          "learning_objective": "...",
          "description": "...",
          "blooms_taxonomy": "...",
          "metadata": [metadata1]
        }
      ]
    }

    - subject_learning_objective: Provide Learning Objectives in detail and using fully formed sentences. Limit it to 100 words.
    - description: In the topic_description add an exhaustive set of topics and subtpics of interest. Use fully formed sentenses. Limit the description to 100 words.
    - blooms_taxonomy: Provide the relevant dimension of Blooms Taxonamy. One value from this set {Remember, Understand, Apply, Analyse, Evaluate, Create}
    - no_of_topics: Provide a count of topics generated.
    - indicator_status: complete or partial. Use complete only when every topic is fully written.

    json schema for the metadata
    {
      "role": "{{role}}",
      "industry": "{{industry}}",
      "level": "{{audience}}",
      "skill": "{{skill}}",
      "code_example_required": true
    }

    Every topic metadata object must include code_example_required as a boolean. Decide it from BOTH the learning_objective AND the description. Do not decide from the Bloom's level or the objective verb alone. A topic whose objective says "Explain" can still require code.

    Set it to true if ANY of these apply:
    - The learner must write, implement, modify, or debug code: a program, an algorithm, a snippet, or a before-and-after refactoring.
    - The topic asks the learner to predict output or answer "what does this code print" or "how many objects are created".
    - The topic's main point is how to use a specific syntax, keyword, or API, and that usage is best shown as a short snippet.
    - The topic contrasts correct and incorrect code, such as a pitfall or an anti-pattern.

    Set it to false when the topic is conceptual, architectural, or vocabulary, complexity analysis without writing a program, tool or command usage such as Git, Maven, or JVM flags, or behavioral or HR preparation. Naming a class while explaining a concept is not enough to set true.

    After generating, re-check every topic against these rules and flag topics of the same kind the same way. Never omit the field.

    Strict: Ensure that each pathway is completely implemented and not just conceptually implemented.
    Validate the json counts for proficiency pathways, subjects and topics and correct the json if found inaccurate.
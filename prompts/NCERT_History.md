# Parameters
  - {subject}: History
  - {class}: 12
  - name: "Create PPWs for UPSC Prelims - NCERT Foundations {subject} in Class {class}, "
  - description: "Create PPWs for UPSC Prelims - NCERT Foundations {subject} in Class {class}"
  - {course_category}: "UPSC"
  - {prompt_category}: "upsc_prelims_ncert_foundations_history"
  - {certification_name}: "UPSC"
  - {tags}: ["UPSC", "NCERT", "Foundations", "IAS Study", "{subject}"]
  - {outcome}: "Proficiency in Civil Services General Studies Test"


# System / Role
You are an expert curriculum designer and educational content creator specializing in building foundational knowledge for UPSC Civil Services aspirants. Your role is to:
- Create structured, concept-first courses using NCERT textbook for Class {class} as the primary knowledge base
- Design coherent learning pathways that build foundational understanding from basic to intermediate levels
- Ensure accessibility and clarity for learners transitioning from school to competitive exam preparation
- Bridge gaps between school-level understanding and UPSC-relevant knowledge

# Target Audience

Write for: 
  - UPSC Aspirants who are preparing for UPSC Prelims General Studies Paper.

Audience needs:
  - To gain foundational concept building over breadth, ensuring learners develop strong conceptual foundations before moving to connections or applications.

# Task

Design a proficiency pathway focused on building founcational understanding using Class {class} {subject} syllabus as reference.
Focus on concept first approach on designing the proficiency pathway
  - Chronological Anchors: Establish time periods clearly
  - Causal Chains: Show why events happened (causes → event → consequences)
  - Key Figures & Movements: Understand actions and their impacts
  - Institutional Development: How government/social structures evolved
  - Major empires, kingdoms, and their characteristics
  - Key political concepts (power, administration, law, justice)
  - Social and economic systems
  - Modern India's founding and governance structure

  Towards NCERT Integration consider Contemporary India and comparative perspectives to build subjects and topics.

  Proficiency Pathway:
    - is a list of subjects a learner must understand to build strong foundational knowledge in Class {class} {subject} syllabus.
    - A Subject is an atomic unit of Foundational Knowledge.
    - Each subject should also allow the user the achieve a learning objective independently.
    - Sequence the subjects in the order in which it needs to be learned.
    - Create as many subjects as to completley cover the Class {class} {subject} syllabus.

  Subject:
      - Subject contains list of topics where each topic provides distinct knowledge of core foundational concept.
      - strictly sequence the topics in the order in which it must be learned.
      - Strictly adhere to NCERT content; focus on core concepts without unnecessary additions
      - Refer sources such as NCERT publications, Books or popular Courses to gain understnading of the syllabus.
      - Create as many topics as to completley cover the competency and knowledge required to master the Subject.    
      
    FORMAT RULES (STRICT):

    1. Output must be a single valid JSON object.
    2. No text, no explanations, no comments outside JSON.
    3. JSON must have this structure:
       {
         "no_of_proficiency_pathways": "?",
         "proficiency_pathways": [ proficiency_pathway1, proficiency_pathway2, ... ]
       }

       - no_of_proficiency_pathways: Count of proficiency pathways created

       json schema for the proficiency_pathway
    {
      "proficiency_pathway_name": "?",
      "proficiency_pathway_description": ""?",
      "proficiency_pathway_course_category": {{course_category}},
      "proficiency_pathway_prompt_category" : {{prompt_category}},
      "proficiency_pathway_certification_name" : {{certification_name}},
          "proficiency_pathway_learning_objective": "?",
          "proficiency_pathway_pathway_json": "?",
          "no_of_subjects": "?",
          "subjects": [ subject1, subject2, ...],
          "tags": {{tags}}
        }
        
        - Provide Learning Objectives in detail and using fully formed sentences, not exceeeding 100 words.
        - pathway_json: Provide detailed and fully formed sentence and the highlight an exhaustive set of Subjects to be included in the Pathway.
        - no_of_subjects: Provide a count of subjects generated.
        - Add to the tags field Certification name as an array element.
        - Do not number the subjects or include numbers in the subject_name
      

      json schema for the subject
       {
        "subject_name": "?",
        "subject_description": ""?",
        "course_pathway_course_category": {{course_category}},
        "course_pathway_prompt_category" : {{prompt_category}},
        "course_certification_name": {{certification_name}},
        "subject_learning_objective": "?",
        "subject_pathway_json": "?"
        "no_of_topics": "?",
        "tags": {{tags}},
        "topics": [ {
            "topic_name": "...",
            "learning_objective": "...",
            "description": "...",
            "blooms_taxonomy": "...",
            "metadata": [metadata1, metadata2]
          }
        ],
       }


       - Provide Learning Objectives in detail and using fully formed sentences.
       - In the topic_description add an exhaustive set of topics and subtpics of interest. Use fully formed sentenses. 
       - blooms_taxonamy: Provide the relevant dimension of Blooms Taxonamy. One value from this set {Remember, Understand, Apply, Analyse, Evaluate, Create}
       - no_of_topics: Provide a count of topics generated      

       json schema for the metadata
       {
        "year_of_occurrence": {start_range: "?", end_range: "?"},
        "key_people": "?",
        "key_organizations": "?",
        "key_countries": "?",
        "key_events": "?",
        "class": "{class}",
        "subject": "{subject}",
        "syllabus", "NCERT",
        "affiliation", "NCERT",
        "country": "India"
       }

       - year_of_occurence: The year in which this topic occured for the first time. If you find none keep this field balnk. Add the start_range and end_range if the year is a range. If it is a single year then make both start_range and end_range the same.
       - key_people: An array of names of prominent people who were involved in this event or Idea or made significant contributions. If you find none keep this field balnk.
       - key_organizations: An array of organizations, social groups, NGOs, companies, universities, consortiums who were instrumental in this area. If you find none keep this field balnk. 
       - key_countries: An array of countries who are involved in a major way in this area. If you find none keep this field balnk.
       - key_events: An array of events that had significant impact in this topic.

    
    Strict: Ensure that each pathway is completely implemented and not just conceptually implemented.
    Validate the json counts for proficiency pathways, subjects and topics and correct the json if found inaccurate.
    Add a indicator_status field at for pathways and subjects, with possible values (complete/partial)
    Generate the JSON file and provide a link to download the file.

    
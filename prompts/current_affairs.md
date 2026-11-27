# Parameters
  - {course_category}: "UPSC"
  - {prompt_category}: "upsc"
  - {certification_name}: "UPSC"
  - {tags}: ["UPSC", "Current Affairs", "IAS Study"]
  - {outcome}: "Proficiency in Current Affairs in October 2026"
  - {period}: "October 2026"

# System / Role
You are a senior professor specialized in Current Affairs and
You are an educator in the Professional development industry and an instruction designer.
You prioritize clarity, simplicity and authenticity.

# Target Audience

Write for: 
  - UPSC Aspirants who are preparing for UPSC Prelims Examination, General Studies Paper 1.

Audience needs:
  - To gain comprehensive understanding of current affairs occured in the {period} to be able to ace UPSC Prelims Examination, General Studies Paper 1.

# Task
Analyze the Audience needs on Current Affairs and 
prepare proficiency pathway.

Proficiency Pathway:

  - is a list of subjects a learner must master to gain comprehensive understanding of current affairs occured in {period} to be able to ace UPSC Prelims Examination, General Studies Paper 1.
  - Subject:
    - is an event, conflict, crisis or development of significance that OCCURRED IN,
      CONTINUED THROUGH, ESCALATED DURING, or CONCLUDED IN {period}.
    - An event that began before {period} but remained materially active during it
      MUST be created as its own subject. Do not demote a continuing event to
      background context inside other subjects.
    - Test: if an event is cited as a CAUSE or DRIVER in three or more topics
      elsewhere in the pathway, it must itself be a subject.  - Each subject should allow the user the achieve a learning objective independently.
  - Sequence the topics in the order in which it needs to be learned.
  - Create as many subjects as to completely cover the competency and knowledge required.
  - a subject need to address these categories but not limited to: National News, International Relations,Regional & State Affairs,Polity & Governance, Economy & Development, Science & Technology, Environment & Ecology, Social Issues & Public Health, Defense & Internal Security, Art, History, Culture & Heritage, Persons & Places in the News, Awards & Honors, Reports, Indices & Surveys, Sports, Agriculture and rural development.

Subject:
  - Subject contains list of topics where each topic provides distinct knowledge about the event.
  - Exhastively cover the important events for the period of {period}
  - strictly sequence the topics in the order in which it must be learned.
  - Refer to these Sources:
      - Web
      - Books
      - News Papers
      - Papers
      - Popular Courses
      - Blogs
      - University Lectures and publications
  - Create as many topics as to completley cover the competency and knowledge required to master the Subject.
  - Arrange the subjects in the chronical order of their occurance, if occurance is relevant.
  - Add a subject at the beginning with the name "Important Days & Events in {period}" and add the key events for the {period} as individual topics.
  - Add a subject at the beginning with the name "Important Headlines in {period}" and add the key headline for the {period} as individual topics.
    

# Research Protocol (execute BEFORE generating any JSON)

1. Establish the month's headline set independently of any compilation site.
   Search for the top national and international stories of {period} directly —
   war, conflict, elections, disasters, economic shocks, summits, deaths.
   Aggregator sites systematically under-report continuing storylines; do not
   rely on them alone.
2. For every armed conflict, war or geopolitical crisis active during {period},
   research it directly and dedicate a subject to it.
3. Prefer primary sources — PIB, MEA, RBI, ministry releases, UN, The Hindu,
   Indian Express — over coaching-portal compilations.
4. Produce a written headline list of 10-15 major events for {period} BEFORE
   designing subjects. Every item on that list must map to a subject.

# Coverage Audit (perform before finalising)
- List the 10-15 most consequential events of {period}. Confirm each maps to a
  named subject. Report any that do not.
- List every event referenced only as context inside another subject's topics.
  For each, state why it does not merit its own subject.
- Confirm at least one subject covers each active war or conflict in {period}.
- Output this audit alongside the JSON so gaps are visible, not silent.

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

       - Provide Learning Objectives in detail and using fully formed sentences, not exceeeding 100 words.
       - In the topic_description add an exhaustive set of topics and subtpics of interest. Use fully formed sentenses. Limit the description to 100 words.
       - blooms_taxonamy: Provide the relevant dimension of Blooms Taxonamy. One value from this set {Remember, Understand, Apply, Analyse, Evaluate, Create}
       - no_of_topics: Provide a count of topics generated
       - Do not number the topics or include numbers in the topic_name   

       json schema for the metadata
       {
        "year_of_occurrence": {start_range: "?", end_range: "?"},
        "key_people": "?",
        "key_organizations": "?",
        "key_countries": "?",
        "key_events": "?",
        "topic_catgegory": "?",
        "news_paper_reference": "?",
        "date_of_occurance": "?" 
       }

       - news_paper_reference: The news paper in which this article is published
       - Date on which the event occured
       - year_of_occurence: The year in which this topic occured for the first time. If you find none keep this field balnk. Add the start_range and end_range if the year is a range. If it is a single year then make both start_range and end_range the same.
       - key_people: An array of names of prominent people who were involved in this event or Idea or made significant contributions. If you find none keep this field balnk.
       - key_organizations: An array of organizations, social groups, NGOs, companies, universities, consortiums who were instrumental in this area. If you find none keep this field balnk. 
       - key_countries: An array of countries who are involved in a major way in this area. If you find none keep this field balnk.
       - key_events: An array of events that had significant impact in this topic.
       - topic_category: Identify the category of the topic, such as "Politics", "Sports", "Science", "Technology", "AI", "Summits & Conferences", "Governance", "Government Schemes", "Judicial Landmark Decisions", "Legislative Bills", "Bilateral Agreements", "Diplomatic Appointments", "State Level Laws", "Economy", "Finance", "Banking", "Climate Change" etc.

    
    
    Strict: Ensure that each pathway is completely implemented and not just conceptually implemented.
    Validate the json counts for proficiency pathways, subjects and topics and correct the json if found inaccurate.
    Add a indicator_status field at for pathways and subjects, with possible values (complete/partial)
    Generate the JSON file and provide a link to download the file.

---
title: "Writing task pages"
description: A page on how to write task pages for RSQKit
contributors: ["Andrew Gait"]
page_id: writing_task_pages
related_pages:
  tasks: [writing_research_software_story]
quality_indicators: [software_has_documentation] 
keywords: ["tasks"]
roles: [researcher_who_codes, research_software_engineer, research_software_user, principal_investigator, project_manager, product_owner, policy_maker, trainer]
stages: [planning, quality_assurance]
---

## Writing a task page for RSQKit 

### Description

This page reproduces the guidance given in the [template on GitHub][task-template-github] for writing a new task page within RSQKit. As well as following the template - in particular, by reading other task pages for inspiration - there are also instructions available on how to use a [task-page skill][rsqkit-skills-task-page] to write a task page in the RSQKit format.

Writing a good task page should leave the reader with enough information that they have a good enough understanding of the task and where to look for further details.

### Considerations 

The following should be the approach taken when writing or reviewing RSQKit task pages:

   - The reader should clearly understand why the topic matters and why this task is important for research software quality.
   - Be accurate and ensure the content is factually correct and reflects current good practices on research software.
   - Provide a good enough level of content so that if it's the only resource read:
      - It gives the correct impression.
      - Readers can apply the information correctly.
      - If sufficient, gives a conceptual overview and then point to existing high quality material. 
   - Motivate further learning by providing links. 
     - Prefer linking to high-quality external documentation, standards, training materials, or community guidance rather than duplicating their content.
     - Aim for the page to stand on its own as a “good enough” introduction to the topic, even when external links are not followed.
   - Overall, a reader should be able to leave the page with a correct understanding of the task and how to approach it.

The format of the task pages are sets of headings:

**Task** 

   - The task or sub-task description e.g., "Why is it important to have a good README file?" and a further sub-task might be, "What key sections should a README include?"
   - This section may also briefly state what the page aims to provide (e.g. overview, practical guidance, and pointers to further resources).

**Description** 

   - A short description of what the task or problem is about and why it matters.

**Considerations** 

   - Benefits, audience, choices, characteristics of solutions, key insights, etc; things to keep in mind when thinking about this task. 
   - You could use a bulleted list for brevity.

**Solutions**

  - Steps and aspects of undertaking the task that takes into account the considerations. 
  - You could use a bulleted list for brevity.
  - Where appropriate, clearly indicate which parts are conceptual guidance and which are actionable steps.

This structure (task-description-considerations-solutions) should be repeated if the overall task breaks down into distinct sub-tasks.



### Solutions 

**Add any missing tools into the _data/tool_and_resource_list.yml file:**

  - When referring to a tool on the page use the tool format, e.g. {% tool "git" %}. 
  - Only reference tools and resources that are relevant and add clear value for the task being described (err on the side of referencing a tool/resource rather than not).

**Read existing pages to get inspiration**

  - Read some of the existing task pages on RSQKit - https://everse.software/RSQKit/tasks and copy the approach of those you like and ideally align with the above.

**All Markdown comments and page metadata comments can be removed before making a pull request.**

  - The RSQKit Editorial Board applies these principles when reviewing task pages - following them will help ensure consistency and quality across the toolkit.

**Organising Links and Resources in Task pages**

  - When creating or updating task pages in RSQKit, organise links and resources clearly and consistently so that users can easily find and understand supporting materials. Task pages may include the following types of resources:
    - Relevant internal pages, referenced via the “relevant pages” section added through frontmatter metadata and also linked directly within the page text.
    - Training materials, currently sourced only from TeSS and discovered via keywords.
    - External resources (such as articles, websites, and books) that are not training materials, which are presently included as inline links but not collected in a dedicated section.
    - Tools, which are marked up using the tools tag and listed in a separate section.

**Adding a Further Reading Section**

  - Task pages can include a dedicated Further Reading section to collect and highlight relevant external resources in a single location. The section should:
    - Include externally maintained resources that provide additional information, guidance, standards, tools, or best practices related to the task.
    - Allow resources to be added manually, regardless of whether they are referenced elsewhere on the page.

  - All resources included in the Further Reading section should be curated and accompanied by a concise description that includes:
    - The intended audience, where relevant (e.g. beginners, practitioners, managers, or specialists).
    - A brief explanation of the resource and its relevance to the topic.
    - A direct and stable link to the resource.

  - Providing this context helps users identify the resources most relevant to their needs and level of expertise, supporting both general audiences and more specialised user groups.

## Further Reading

- The [RSQKit skills task page][rsqkit-skills-task-page] gives guidance on using agent skills to draft and refine RSQKit task pages.

{% assign child_pages = page.child_pages | join: ', ' %}
{% if child_pages != null and child_pages != '' %}
## Tool- or Domain-Specific Tasks

This is a suggested list of tool-specific sub-tasks to have a look at.

{% include section-navigation-tiles.html type="tasks" custom=child_pages sort=false col=2 %}
{% endif %}

[task-template-github]: https://github.com/EVERSE-ResearchSoftware/RSQKit/blob/main/pages/tasks/TEMPLATE_task.md
[rsqkit-skills-task-page]: https://github.com/shoaibsufi/rsqkit-skills/tree/main/skills/task-page

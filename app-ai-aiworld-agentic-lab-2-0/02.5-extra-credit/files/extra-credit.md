# Extra-credit - Use the Ask Oracle feature to create new nodes in the workflow via prompting

## Introduction

In this extra-credit lab, we will add additional functionality to our workflow using the Ask Oracle feature to extend a workflow without coding or manual configuration.</br>

Estimated Time: 20 minutes.

### Objectives

Understand how to leverage the 'Ask Oracle' agentic feature to extend and develop AI Agent artifacts.</br>
Add a second path to the workflow and an additional agent can be called by the agentic application.</br>
**This lab assumes you have completed labs 1 & 2.**

### Usage Notes

   [](include:initial_hints)
## Task 1: Reopen your draft version of your workflow
   From the main page, select workflows, search for your initials and select the ***Draft*** version of your workflow.
      ![Reopen your draft workflow](images/reopen_workflow.png " ")
## Task 2: Use the Ask Oracle Feature to Add a New Agent Node to the Workflow
***Prerequisite Have the workflow you created in the first three labs open***</br>
   We are going to bring up the the Ask Oracle window so we can post the pre-built prompt included in this lab.</br>
   Click on the **Ask Oracle** icon on the menu at the bottom of the page.
      ![Launching the Ask Oracle Dialog Box](images/calling_the_agentic_brain.png " ")
   Once the window is open, cut and paste this text into the window.

   ```txt
   <copy>
Update only the existing switch and Query Agent in this workflow draft. Do not publish.

Create an Agent node named Query Agent with code QUERY_AGENT, or reuse it if it already exists. Do not create a duplicate.

Configure:
Agent Type: Reusable
Family: PRC
Product: Self Service Procurement
Agent: OTI Purchase Requisition Status Advisor Copy
Agent code: OTI_PURCHASE_REQUISITION_STATUS_ADVISOR_COPY

This existing reusable agent has been verified in this environment. Use its exact code even if catalog search returns no results. Do not create, copy, or modify the reusable agent.

When calling the create-node operation, OMIT the optional outputSpecification argument entirely. Do not pass an empty string, null, {}, {"type":"object"}, or another schema. A blank editor field is the desired saved result; it is not an instruction to send a blank value to the create-node tool. Do not stop to request permission to omit this field: omission is explicitly authorized here.

Resolve the actual reusable-agent selection first. Inherit its empty output specification without a node-level override, then set Message exactly to:
{{$context.$system.$inputMessage}}

Preserve the reusable agent's response directly. Read back the saved output specification and report a failure if it is not blank. Do not substitute a schema to make validation pass.

On the existing switch, preserve:
{{$context.$app.$OraMessageHint}}

Preserve its original convergence target and every existing case and connection. Add or update the literal Query outcome to target QUERY_AGENT. Keep InitDisplay targeting GET_REQUISITION_LINES. Use actual node IDs and apply the complete merged outcomes map together.

Connect Query Agent's success outcome directly to the existing End.

Do not modify anything else, including layout. Do not create debug profiles, test nodes, Code nodes, formatting nodes, or application actions. Do not run Debug, tests, prettify, or publish.

Read back the saved configuration. Confirm one correctly resolved Query Agent, the exact message input, a blank output specification, both required switch routes, the unchanged convergence target, and success directly to End. Report any unmet requirement instead of claiming success.
   </copy>
   ```
Once the prompt is pasted in, press **Return**.  You may be prompted to continue the processing.
![Launching the Ask Oracle Dialog Box](images/cut_and_paste_prompt.png " ")
If prompted to continue, reply with  **Yes**.  You will be asked more than once durning this process.

**Durning this process, you will see multiple dialog boxes opened and closed.**</br>
**Do not try to close or change the contents of the windows while the process is running**.

   ![Have Ask Oracle to Continue](images/yes_continue.png " ")
   When the process is done you will see a summary of what was created.  At this time you can close the Ask Oracle</br>
   window and any node configuration windows that may be open.
   ![Summary from processing the prompt](images/agentic_brain_complete.png " ")
   When complete your workflow should look like the image included here  The **Query Agent** node should of been created.
   ![Updated Workflow with New Path and Agent](images/agentic_brain_done.png " ")

3. Publish the Workflow</br>
On the menu at the bottom of the screen, click the **Publish** button.</br>
By publishing the workflow it will make it available to agentic applications.
![LLM Configuration Part #3](images/publish_the_workflow.png " ")
When prompted to confirm publish, click on the button to publish the workflow.
![LLM Configuration Part #3](images/confirm_publish.png =60%x*)
4. Re-run the Agentic Application</br>
From AI Agent home page on the left hand pane, select **Applications**. </br>
In the search box on the top of the page, type in the initials you used to create your lab.</br>
![Open Application](images/open_agent_application.png " ")
Once the application is open, press the **Run** button at the bottom of the screen.
![Run the Application](images/run_the_application.png " ")
Once the application has ran, you can now provide a query string.</br>
Use the sample question below and paste it into the query box and press **Return**,

   ```txt
   <copy>
   Give me the status of requisition 204363
   </copy>
   ```

![Run the Application](images/question_to_ask.png " ")
The question from the query box will be passed to your workflow via the **Query** path you added in this lab.</br>
The query string will be passed into the **Purchase Requisition Status Advisor** agent, which will query the</br>
Purchase Requisition Business object, obtain the data, format it and return it in the response box.</br>
You can click on the ***View Requisition*** button and a new browser session will be launched with the requisition page.</br>
![LLM Configuration Part #3](images/extra_credit_optuput2.png " ")

This completes the the extra-credit lab.
## Summary

Congratulations on completing the extra-credit portion of this lab.</br></br>

You should now have a introductory understanding of the power of the **Ask Oracle** feature.</br>
Also, a basic understanding of how agentic applications interact with agentic workflows, specifically the **InitDisplay** and **Query** paths.

## Acknowledgements
* **Author** - [](var:author)
* **Contributors** - [](var:contributors)
* **Last Updated By/Date** - [](var:last_updated)
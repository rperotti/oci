# Extend the workflow using the Ask Oracle feature to create new nodes in the workflow via prompting

## Introduction

In this lab, we will add additional functionality to our workflow using the Ask Oracle feature to extend a workflow without coding or manual configuration.</br>

Estimated Time: 20 minutes

### Objectives

Understand how to leverage the 'Ask Oracle' agentic feature to extend and develop AI Agent artifacts.</br>
Add a second path to the workflow and an additional agent can be called by the agentic application.</br>

### Usage Notes

   [](include:initial_hints)
## Task 1: Reopen your draft version of your workflow
   From the main page, select workflows, search for your initials and select the ***Draft*** version of your workflow.
      ![Reopen your draft workflow](images/reopen_workflow.png " ")
## Task 2: Use the Ask Oracle Feature to Add a New Agent Node to the Workflow
   We are going to bring up the the Ask Oracle window so we can post the pre-built prompt included in this lab.</br>
   Click on the **Ask Oracle** icon on the menu at the bottom of the page.
      ![Launching the Ask Oracle Dialog Box](images/calling_the_agentic_brain.png " ")
   Once the window is open, cut and paste this text into the window.

   ```txt
   <copy>
Modify only the currently open workflow draft. Do not publish.

The existing reusable agent to use is:
Name: OTI Claw Retrieve All Requisitions
agentCode: OTI_CLAW_RETRIEVE_ALL_REQUISITIONS
Family code: PRC
Product code: SSP (display label: Self Service Procurement)

This agent is a configured requisition inquiry agent. Its name does not mean you should retrieve every requisition for a status question. Preserve the agent's existing behavior.

AGENT IDENTITY
Use the existing agent above. Search for its exact name if agent discovery is needed. The supplied agentCode is the resource identity, not its display name. If search-agents returns no matches, do not infer that the resource is absent and do not create another agent. Use the supplied existing agentCode directly in the supported reusable Agent node configuration. If a configuration operation actually rejects that code, stop and report the operation and error. Never substitute a different agent or leave an unresolved placeholder.

WORKFLOW CHANGES
1. Inspect the workflow graph. Reuse QUERY_AGENT if it exists. Otherwise add one Agent node named Query Agent, code QUERY_AGENT. If the Query case already has a dedicated Agent node, reuse that node instead of creating a duplicate. Do not repurpose the InitDisplay agent.
2. Configure backend node type AGENT, metadata.type REUSABLE, and metadata.agentCode OTI_CLAW_RETRIEVE_ALL_REQUISITIONS. Family/product are lookup context, not extra node metadata fields.
3. Set the node's normal string message input to exactly:
{{$context.$system.$inputMessage}}
Do not create a private prompt input. Preserve the selected reusable agent's declared input and output contracts. This agent has no extra input variables and an empty output schema; add no output schema or JSON wrapper.
4. In this Query node's App Experience, select Card (ORA_LAYOUT_CARD). Do not select Artifact Preview. Do not modify the reusable agent's own prompts, tools, topics, output schema, or summarization settings.
5. Locate the existing switch whose caseExpression is:
{{$context.$app.$OraMessageHint}}
Preserve that expression and the existing convergence target exactly. Add or reuse its exact case value Query. Connect:
Switch Query case -> QUERY_AGENT -> existing End
Set QUERY_AGENT's normal success outcome directly to End. Do not invent a normal failure outcome. Do not add any Code, LLM, RETURN, or other formatting node after Query Agent.
6. If BUILD_REQUISITION_QUERY_RESULT exists on the Query path, disconnect it only from that path. Preserve the node and unrelated connections. Keep the entire InitDisplay path, its nodes, prompts, and connections unchanged. Preserve every other unrelated workflow setting and branch.

RESPONSE CONTRACT
Return the selected agent's factual answer directly. Preserve its oraInfoDisplay block unchanged. Do not summarize, rewrite, JSON-wrap, escape, or replace it. The existing agent supplies status, current approver when available from authorized data, and exactly one compact View requisition card when a valid RequisitionHeaderId is returned. Keep its complete URL in properties.link.action; add no navigation handlers or application actions. If no accessible record or valid header ID is returned, preserve the agent's factual explanation and do not invent a card or identifier. No embedded requisition preview, artifactPreviewWidget, or iframe.

Do not modify agentic application configuration or publish anything.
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

3. Run the two paths in the debugger
In this section we will run the workflow in the debugger and test the two workflow paths.</br>

   ![Run the debugger](images/run_debug.png " ")
Click on the Debug on the bottom menu to start the debugger.</br>
   ![Select initDisplay](images/run_init_display.png " ")
   Once in Debug mode, *click on the debug profiles button*.</br>
   Select the *InitDisplay* profile by clicking on it.  Once it is selected,</br>
   You will see the *Run* button enabled.</br>
   Click on the *Run* button to start the debug session</br>

   ![Debug output for initDisplay](images/init_display_output_debug.png " ")
   The debug output will be displayed.  You can see the text result that the LLM is returning</br>
   To the agentic application.  The agentic application will use this returned text to render</br>
   the output in the display. 

4. Publish the Workflow</br>
On the menu at the bottom of the screen, click the **Publish** button.</br>
By publishing the workflow it will make it available to agentic applications.
![LLM Configuration Part #3](images/publish_the_workflow.png " ")
When prompted to confirm publish, click on the button to publish the workflow.
![LLM Configuration Part #3](images/confirm_publish.png =60%x*)

## Summary
Congratulations on completing this lab!  Now you have an agentic workflow that is ready to be ran</br>
an agentic application.</br></br>
You should now have a introductory understanding of the power of the **Ask Oracle** feature.</br>
Also, a basic understanding of how agentic applications interact with agentic workflows, specifically the **InitDisplay** and **Query** paths.

## Acknowledgements
* **Author** - [](var:author)
* **Contributors** - [](var:contributors)
* **Last Updated By/Date** - [](var:last_updated)
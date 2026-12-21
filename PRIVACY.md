# Ask By privacy policy

Last updated: 21 December 2026

Ask By is an app for Jira. It shows the last day to cancel a contract or ask for more time, and whether the linked Jira work will be finished by then.

## Where your data is

Ask By runs on Atlassian Forge, and everything it saves is kept in Atlassian's own storage for your site. It has no servers of its own and doesn't send your data to any outside service. It has no ads and no tracking.

## What it saves

- The agreement details you enter: name, reference, who it is with, where to send notice, dates, notice period and cost.
- The sentence about notice, if you paste a contract. The rest of the contract isn't saved. On the Ask By page it is read in your browser. If you give a contract to the Ask By agent instead, Rovo and Ask By read it on Atlassian's servers.
- Which Jira work items are linked to an agreement.
- A list of changes to each agreement, with the time of each change. It doesn't record who made them.
- The last warning it gave, so it doesn't repeat itself.

Ask By doesn't save Atlassian account IDs, names or email addresses of Jira users. If you type personal details into a field yourself, such as a supplier's email address, they are saved as part of that agreement.

## What it reads and changes in Jira

- It reads linked work items and their child items: key, title, due date and status.
- It reads up to 50 finished work items in the same project, with their finish dates and every change to their due dates, to see how late work usually runs. It doesn't use or save who made a change. This is about the project, never a person, and these items aren't saved.
- It adds a comment to a work item when an answer gets worse. You can turn this off for each agreement.
- It puts a small label on linked work items so Jira search can find them: the status, the last day to act and the agreement's name. Anyone who can open the work item can read it. It never includes the cost, and it is removed when you unlink the work or delete the agreement.
- It changes due dates only when you confirm it, on screen or in the agent's chat.
- It creates work items only when you load the sample agreements, and deletes those when you remove the samples.

## Who can see an agreement

People who can open its Jira project. If you choose to share an agreement in search, everyone on your site can find its name, reference, who it is with, dates and status, but not its cost or Jira work items.

If you use the Ask By agent, Rovo processes your question and the answer. Atlassian's own terms cover that.

## Logs

If something fails, Ask By writes a short technical message to Atlassian's log, which the developer can read to fix problems. It can include internal IDs, such as an agreement's or a project's, and the error details.

## Deleting your data

You can delete an agreement at any time, and that removes it from Ask By's storage. If you uninstall the app, Atlassian deletes the app's stored data under its own retention rules.

## Questions

Open an issue in this repository. Please don't put private contract details in it.

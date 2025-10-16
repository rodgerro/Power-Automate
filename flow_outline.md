# Flow Outline (Step-by-Step)

Flow name: Daily Stakeholder Digest
Trigger: Recurrence -> Every 1 day at 9:00 AM (Central Standard Time)

0) Initialize variables
- vTimeZone (String) = Central Standard Time
- vNow (String) = utcNow()
- vDateLocal (String) = convertTimeZone(utcNow(),'UTC', variables('vTimeZone'), 'yyyy-MM-dd')

1) Get data (SharePoint)
Get items
Site: https://YOURTENANT.sharepoint.com/sites/PMO
List: Issues
Filter:
Status ne 'Closed' and DueDate le @{utcNow()}
Order by: DueDate asc

2) Select (shape data)
From: body('Get_items')?['value']
Map:
Title -> item()?['Title']
Status -> item()?['Status']?['Value']
Owner -> if(empty(item()?['Owner']?[0]?['Email']),'(unassigned)', item()?['Owner']?[0]?['Email'])
Due -> formatDateTime(item()?['DueDate'],'yyyy-MM-dd')
Priority -> item()?['Priority']?['Value']
Link -> if(empty(item()?['Link']?['Url']),'',item()?['Link']?['Url'])

3) Condition: @greater(length(body('Select_Overdue_Active')), 0)

YES branch:
- Create CSV table (Automatic) from body('Select_Overdue_Active')
- Compose - TeamsBody:
  **Daily Issues Digest - @{variables('vDateLocal')}**
  Items: @{length(body('Select_Overdue_Active'))}
  | Title | Owner | Due | Priority | Status |
  |---|---|---|---|---|
  @{join(
    select(
      body('Select_Overdue_Active'),
      concat('| ', coalesce(item()?['Title'],'(no title)'),
                  ' | ', coalesce(item()?['Owner'],'(n/a)'),
                  ' | ', coalesce(item()?['Due'],'(n/a)'),
                  ' | ', coalesce(item()?['Priority'],'(n/a)'),
                  ' | ', coalesce(item()?['Status'],'(n/a)'),' |')
    ),
    decodeUriComponent('%0A')
  )}

- Teams: Post message in a chat or channel -> outputs('Compose_-_TeamsBody')
- Outlook: Send an email (V2)
  To: you@example.com
  Subject: Daily Issues Digest - @{variables('vDateLocal')} (Items: @{length(body('Select_Overdue_Active'))})
  Body: Attached CSV of open/overdue items. A quick markdown view is posted in Teams.
  Attachment Name: Issues_Digest_@{variables('vDateLocal')}.csv
  Attachment Content: Create CSV table output

NO branch:
- Teams: Post message: Daily Issues Digest - @{variables('vDateLocal')} No open or overdue items.
- Outlook: Send email with subject: Daily Issues Digest - @{variables('vDateLocal')} (No items)

4) Run logging
SharePoint - Create item to FlowRunLog
RunDate: @{variables('vDateLocal')}
ItemCount: @{length(body('Select_Overdue_Active'))}
Outcome: @{if(greater(length(body('Select_Overdue_Active')),0),'Sent digest','No items')}

5) Error handling
Use Scope - Main and Scope - Catch (run after has failed). Send a Teams/Email alert with basic error details.

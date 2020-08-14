# Краткое руководство по использованию REST API

- Jira предоставляет мощный API, с помощью которого можно выполнить практически любые действия и получить любую информацию.
- Официальной документации по API, как правило, достаточно: https://developer.atlassian.com/server/jira/platform/rest-apis/
- Не смотря на все попытки Atlassian реализовать единообразный API, он получился достаточно разнородным.
- Базовые поля и пользовательские поля хранятся и передаются совершенно разным образом - это надо учитывать при реализации интеграции.
- На текущий момент существуют готовые библиотеки на всех популярных языках программирования для организации клиента API Jira.
- В Jira API реализован принцип распаковывающихся сущностей, т.е. по умолчанию возвращается основная информация, а с указанием дополнительных параметров, можно получить дополнительную связанную информацию - для этого используется `expand`.

Чтобы поиграться с примерами, можно использовать простейший [мок-сервер](https://github.com/jeyroik/extas-jira-mock "Перейти к extas-jira-mock").

# Использование `expand`

Разберём на примере:

- `GET https://<your jira domain>/rest/api/2/issue/<issue key>`, где `<issue key>` выглядит примерно как `JR-218`.

Данный запрос вернёт примерно следующий ответ

```json
{
	"expand": "renderedFields,names,schema,operations,editmeta,changelog,versionedRepresentations",
	"id": "96263",
	"self": "https://<jira domain>/rest/api/2/issue/96263",
	"key": "JR-1",
	"fields": {
		"fixVersions": [],
		"customfield_11200": null,
		"customfield_10111": null,
		"resolution": null,
		"customfield_11201": {
			"self": "https://<jira domain>/rest/api/2/customFieldOption/10502",
			"value": "S3 Major",
			"id": "10502"
		},
		"customfield_10112": null,
		"customfield_10104": {
			"self": "https://<jira domain>/rest/api/2/customFieldOption/10100",
			"value": "M",
			"id": "10100"
		},
		"lastViewed": "2020-08-14T10:49:32.543+0300",
		"priority": {
			"self": "https://<jira domain>/rest/api/2/priority/3",
			"iconUrl": "https://<jira domain>/images/icons/priorities/medium.svg",
			"name": "Medium",
			"id": "3"
		},
		"labels": ["example"],
		"timeestimate": null,
		"aggregatetimeoriginalestimate": null,
		"versions": [],
		"issuelinks": [],
		"assignee": null,
		"status": {
			"self": "https://<jira domain>/rest/api/2/status/10000",
			"description": "",
			"iconUrl": "https://<jira domain>/images/icons/statuses/open.png",
			"name": "To Do",
			"id": "10000",
			"statusCategory": {
				"self": "https://<jira domain>/rest/api/2/statuscategory/2",
				"id": 2,
				"key": "new",
				"colorName": "blue-gray",
				"name": "To Do"
			}
		},
		"components": [],
		"aggregatetimeestimate": null,
		"creator": {
			"self": "https://<jira domain>/rest/api/2/user?username=jeyroik",
			"name": "jeyroik",
			"key": "jeyroik",
			"emailAddress": "jeyroik@<domain>",
			"avatarUrls": {
				"48x48": "https://<jira domain>/secure/useravatar?ownerId=jeyroik&avatarId=11301",
				"24x24": "https://<jira domain>/secure/useravatar?size=small&ownerId=jeyroik&avatarId=11301",
				"16x16": "https://<jira domain>/secure/useravatar?size=xsmall&ownerId=jeyroik&avatarId=11301",
				"32x32": "https://<jira domain>/secure/useravatar?size=medium&ownerId=jeyroik&avatarId=11301"
			},
			"displayName": "JeyRoik",
			"active": true,
			"timeZone": "Europe/Moscow"
		},
		"subtasks": [],
		"reporter": {
			"self": "https://<jira domain>/rest/api/2/user?username=jeyroik",
			"name": "jeyroik",
			"key": "jeyroik",
			"emailAddress": "jeyroik@<domain>",
			"avatarUrls": {
				"48x48": "https://<jira domain>/secure/useravatar?ownerId=jeyroik&avatarId=11301",
				"24x24": "https://<jira domain>/secure/useravatar?size=small&ownerId=jeyroik&avatarId=11301",
				"16x16": "https://<jira domain>/secure/useravatar?size=xsmall&ownerId=jeyroik&avatarId=11301",
				"32x32": "https://<jira domain>/secure/useravatar?size=medium&ownerId=jeyroik&avatarId=11301"
			},
			"displayName": "JeyRoik",
			"active": true,
			"timeZone": "Europe/Moscow"
		},
		"aggregateprogress": {
			"progress": 0,
			"total": 0
		},
		"progress": {
			"progress": 0,
			"total": 0
		},
		"votes": {
			"self": "https://<jira domain>/rest/api/2/issue/JR-1/votes",
			"votes": 0,
			"hasVoted": false
		},
		"worklog": {
			"startAt": 0,
			"maxResults": 20,
			"total": 0,
			"worklogs": []
		},
		"issuetype": {
			"self": "https://<jira domain>/rest/api/2/issuetype/3",
			"id": "3",
			"description": "A task that needs to be done.",
			"iconUrl": "https://<jira domain>/secure/viewavatar?size=xsmall&avatarId=10318&avatarType=issuetype",
			"name": "Task",
			"subtask": false,
			"avatarId": 10318
		},
		"timespent": null,
		"project": {
			"self": "https://<jira domain>/rest/api/2/project/13105",
			"id": "13105",
			"key": "JR",
			"name": "JR",
			"projectTypeKey": "software",
			"avatarUrls": {
				"48x48": "https://<jira domain>/secure/projectavatar?avatarId=10503",
				"24x24": "https://<jira domain>/secure/projectavatar?size=small&avatarId=10503",
				"16x16": "https://<jira domain>/secure/projectavatar?size=xsmall&avatarId=10503",
				"32x32": "https://<jira domain>/secure/projectavatar?size=medium&avatarId=10503"
			}
		},
		"aggregatetimespent": null,
		"resolutiondate": null,
		"workratio": -1,
		"watches": {
			"self": "https://<jira domain>/rest/api/2/issue/JR-1/watchers",
			"watchCount": 1,
			"isWatching": true
		},
		"created": "2020-08-14T10:49:32.192+0300",
		"updated": "2020-08-14T10:49:32.192+0300",
		"timeoriginalestimate": null,
		"description": "This is an example issue.",
		"timetracking": {},
		"customfield_12700": [{
			"self": "https://<jira domain>/rest/api/2/customFieldOption/11900",
			"value": "Да",
			"id": "11900"
		}],
	
		"attachment": [],
		"summary": "Example",
		"customfield_12301": {
			"self": "https://<jira domain>/rest/api/2/customFieldOption/11302",
			"value": "Production",
			"id": "11302"
		},
		"environment": null,
		"duedate": null,
		"comment": {
			"comments": [],
			"maxResults": 0,
			"total": 0,
			"startAt": 0
		}
	}
}
```

Необходимо обратить внимание на: `"expand": "renderedFields,names,schema,operations,editmeta,changelog,versionedRepresentations"`

Это список возможной дополнительной информации по задаче. Чтобы использовать `expand`, достаточно просто указать его в get-параметрах:

`GET https://<your jira domain>/rest/api/2/issue/<issue key>?expand=renderedFields,editMeta`

- Как видно из примера выше, пользовательские поля возвращаются как `customfield_<id>`. Чтобы получить названия этих полей, как раз и потребуется использовать expand, а именно `names`: `?expand=names`.
- Чтобы выяснить, какие поля доступны при редактировании, необходимо использовать expand `editMeta`.
- Про остальные expand'ы можно почитать в официальной документации.

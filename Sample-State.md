```{
  entities: {
    projects: {
      1: {
        id: 1,
        team_id: 2, 
	title: “MVP Creation”, 
	description: “Assign teams, projects, and deadlines”, 
	due_date: May 5
      },
      2: {
        id: 2,
        team_id: 5, 
	title: “Pitch Deck Editing”, 
	description: “Redesign pitch deck, ensure citations”, 
	due_date: June 1
      },
      3: {
        id: 3,
        team_id: 1, 
	title: “Publish New Recipes”, 
	description: “Curate and trial new recipes”, 
	due_date: April 11
      },
    },
    Tasks: {
      4: {
        id: 4, 
        project_id: 6, 
	user_id: 12, 
	title: “Combine 2018 and 2019 spreadsheets”, 
	description: “Folder 2018 on desktop, folder 2019 in documents, upload to dropbox, update graphs”, 
	due_date: May 15, 
	priority_level: high, 
	progress: “in progress”
      },
      22: {
        id: 22, 
        project_id: 11, 
	user_id: 9, 
	title: “Send Invitations”, 
	description: “Confirm guest list with Cynthia, edit invitations, send them”, 
	due_date: July 10th, 
	priority_level: medium, 
	progress: “not started” 
      },
    },
    users: {
      11: {
        id: 11,
        first_name: “Sam“,
	last_name: “Schuler”, 
        email: “sschuler@company.net”, 
        company_id: 3, 
	projects: [2,1], 
	tasks: [12, 31, 62]
      },
      19: {
        id: 19,
        first_name: “Elle“,
	last_name: “Woods”, 
        email: “ellie@blondie.com”, 
        company_id: 5, 
	projects: [3], 
	tasks: [11, 12]
      },
    },
    sections: {
      10: {
        id: 10,
       	name: “Operations”, 
        prevId: 3, 
        nextId: 6
      },
      2: {
        id: 2,
       	name: “Fundraising”, 
        prevId: 11, 
        nextId: 8
      },
    }
    teams: {
      5: {
        id: 5,
	company_id: 12
      },
      8: {
        id: 8,
       	company_id: 10
      },
    team_members: {
      30: {
        id: 30,
	user_id: 10,
	team_id: 14
      },
      7: {
        id: 7,
	user_id: 1, 
	team_id: 3
      },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    assignTaskForm: [“Assignee must be a team member”],
  },
  session: { currentUserId: 25 }
}
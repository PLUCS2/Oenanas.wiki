```{
  entities: {
    projects: {
      1: {
        id: 1,
        teamId: 2, 
        ownerId: 25, 
	title: “MVP Creation”, 
	description: “Assign teams, projects, and deadlines”, 
	dueDate: May 5
      },
      2: {
        id: 2,
        teamId: 5, 
        ownerId: 8, 
	title: “Pitch Deck Editing”, 
	description: “Redesign pitch deck, ensure citations”, 
	dueDate: June 1
      },
      3: {
        id: 3,
        teamId: 1, 
        ownerId: 3, 
	title: “Publish New Recipes”, 
	description: “Curate and trial new recipes”, 
	dueDate: April 11
      },
    },
    tasks: {
      4: {
        id: 4, 
        projectId: 6, 
	assignedId: 12, 
	creatorId: 30, 
	sectionId: 3, 
	prevId: 18, 
	nextId: 22, 
	title: “Combine 2018 and 2019 spreadsheets”, 
	description: “Folder 2018 on desktop, folder 2019 in documents, upload to dropbox, update graphs”, 
	dueDate: May 15, 
	priorityLevel: high, 
	progress: “in progress”
      },
      22: {
        id: 22, 
        projectId: 11, 
	assignedId: 8, 
	creatorId: 8, 
	sectionId: 3, 
	prevId: 4, 
	nextId: 2, 
	title: “Send Invitations”, 
	description: “Confirm guest list with Cynthia, edit invitations, send them”, 
	dueDate: July 10th, 
	priorityLevel: medium, 
	progress: “not started” 
      },
    },
    users: {
      11: {
        id: 11,
        firstName: “Sam“,
	lastName: “Schuler”, 
        email: “sschuler@company.net”, 
        role: "CEO", 
        pronouns: "she/her", 
        aboutMe: "I love what I do", 
	projects: [2,1], 
	tasks: [12, 31, 62]
      },
      19: {
        id: 19,
        firstName: “Elle“,
	lastName: “Woods”, 
        email: “ellie@blondie.com”, 
        role: "Chef", 
        pronouns: "she/her", 
        aboutMe: "I like to bake pink foods", 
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
	description: "Manage finances of merger--accounting"
      },
      8: {
        id: 8,
       	description: "Cloud Foundation Board" 
      },
    teamMembers: {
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
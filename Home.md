Welcome to the lazySQL wiki!

Overview
Name
lazySQL
Goals
JSON in, single file at chosen location with a string in it
Module with CLI
JSON in, multiple files with strings in it
Require some parsing, files with names of keys
JSON in, multiple files with model definitions
Included Sequelize fields
Sequelize.define
Validations (type, allow null, etc)
JSON in, multiple files with model definitions and associations
Index file
GUI

Example Input

{
	Order: {
		status: {
Type: Sequelize.STRING,
defaultValue: 
		},
		sessionId: {
			Type: Sequelize.STRING,
}
},
Review: {
	value: {
Type: Sequelize.INTEGER,
			allowNull: false
		},
},
OtherTable: {
	field/column: {
	},
	...
},
...
}

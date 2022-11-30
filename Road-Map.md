An outline of areas in need of effort.

# Create a 'Demo' project
At present, Transformation Generator has no demo project to easily demonstrate its capabilities to a new user. In addition to providing the opportunity to show what transformation generator is and how to use it, such a project would also provide an example for others to follow in creating their own projects.

The key ingredient to a demo project is a "sample" database along with some sample data. The sort of sample, demo, or test database you might see in a training course. This is as basic as a small postgres or MySql database that we can export to CSV, along with schema information. 

Ultimately, we just want CSV files and schema definition files to check in for our project. We will create the rest.

## Demo database requirements

The demo database should meet the following requirements:

1. Available via a free license. We intend to check the schema and data into our project. 

2. Relatable to humans. A database for something like a store, employees, or otherwise representing a physical real world analogy. We are going to need to do some basic analytics, joins, filtering, etc., and it is a lot easier to do this with concepts we understand. 

3. A relatively small number of tables. Something like a half dozen, to perhaps a dozen if there are some supporting reference tables. We intend to check files representing the database into our repository, so we want it to be small.

4. Sample data. We need to check in something like CSV sample data. We need to make sure the number of rows is small, probably a few hundred to a thousand total rows across all tables. The data should also be of good quality, with matching joins. 

5. An available schema. We want to know the types of fields, and other key attributes. 

## Demo project - next steps

Once we have our demo database table definitions and sample data, we can create the demo project.

For this we will need to do the following:
1. First, we need to make up some business requirements. What this means depends on the sample database. For example, if we have a demo database for an online store, then we might devise some reports to break sales down by different categories. We can look at available TG features to see what kinds of transformations to add. 

2. Once we have our business requirements, we can create "data mapping" files to represent the transformations. The current format for this is a painful CSV format. Rather than using our ugly CSV mapping file format, I was thinking of creating a new format. Regardless of format, the data mapping files need to have the transformation rules encoded. I can help with this.

3. Transformation Generator requires project-level configuration files, as well as data-mapping level configuration files. Initially, we need to create these configuration files.... Also an ugly CSV format. However, I would also like to modify Transformation Generator so it no longer requires these files. If we can do this, the demo project will only require data mapping files and not the various other levels of configuration.

# File formats
## New, simplified "data mapping" file format

Currently, data mapping files are incredibly ugly CSV. You can go into the Resources directory of the test folder and see for yourself. 
### Current Data Mapping format
1. A single data mapping file describes the transformations to a single target table. Each data mapping file corresponds to one query.
2. A data mapping file has one row per field in the "target table." Fields which have no mappings and are not required can be omitted.
3. Each row in a data mapping has a single transformation expression. A transformation expression is a SQL query describing how to produce just that one single filed.
4. Multiple data mapping files can exist for the same target table. These will each generate a separate query. 
5. Lots of extra rows and columns and stuff. Does include provisions for things like comments.

## New, simplified "configuration" file format
I have an idea for a new text file format.
The first section of the file will allow the definition of certain parameters corresponding to the data mapping. E.g., target table name. 

What follow are one or more SQL queries. Each SQL query must conform to the following requirements:
Each query must have either:
1. All of the selected columns corresponding to each of the target table columns in the appropriate order and cast to the appropriate type. Schema optional. 
- OR -
2. All columns aliased using "AS" with the appropriate target column name from the target table. Columns can be in any order, and columns may be omitted. Unsure yet about types. Schema required.

So in essence, the user writes the query according to these restrictions. Then, combined with the schema files, we can determine exactly which transformation rules are being applied table wide and to individual columns. This is key for field-level data lineage.



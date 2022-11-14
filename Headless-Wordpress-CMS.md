# Wordpress CMS
For Wordpress login credentials, please contact a team lead.

## Gatsby Query Format
This is a quick guide on querying in GraphQL and Gatsby!

First, `import { graphql, useStaticQuery } from "gatsby";`
A `StaticQuery` retrieves the data at build time.

Use the syntax `useStaticQuery(graphql``)` to retrieve data. 
The GraphiQL instance should give you the output to paste in between the backticks.

Here's an example of a query:
```
const officers = useStaticQuery(graphql`
    query {
      allContentfulOfficer(sort: { fields: [order] }) {
        edges {
          node {
            major
            name
            position
            photo {
              gatsbyImageData(
                placeholder: BLURRED
                resizingBehavior: FILL
                formats: AUTO
              )
            }
          }
        }
      }
    }
 `);
```
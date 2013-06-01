The survey collects responses according to the following pseudo-hierarchical data structure. We will begin by defining some terms:

**Archdomain:** any category of specific subdomains. E.g., the archdomain of "Facebook" is "Social Networks," and furthermore, the archdomain of generic "other Social Networks" is "Social Networks."

**Subdomain:** a domain within an archdomain. E.g. the subdomain "Xbox 360" is a member of archdomain "Digital Gaming Platforms."

* _Specific subdomain:_ a domain within an archdomain that is survey-defined, e.g. "Steam" and "World of Warcraft."

* _General subdomain:_ a domain within an archdomain that is participant-defined, and can be anything written in the "definition" fields of the "other / additional" domain questions.

**Demo:** the demographic data of the participant taking the survey.

**Crossover:** the crossover account data for the participant.

The responses are stored in a JSON object (all internal object keys are strings), finalAnswers (client-side), and adhere to the following structure:

```
{
  Demo: {
    birth-year: int,
    country: string,
    education: string,
    sex: string
  },

  // The Blogs and Emails sections are unique (boolean value of use in stage I) and follow the same syntax
  Blogs: {
    Blogs: {
      // There can be 0 <= n <= 5 frequency-of-use counters based on the user's response
      frequency0: string,
      frequency1: string,
      ...
      frequency4: string,

      // The "purpose" section is the free-response asking about the subdomain's function
      purpose: text
    }
  },

  // All other archdomains ask how many accounts / avatars / etc. a participant has
  Online Forums: {
    // Specific subdomains are survey-defined, and are domains such as "Facebook" and "Twitter"
    Reddit: {
      frequency0: string,
      frequency1: string,
      ...
      frequency4: string,
      purpose: text
    },

    // General subdomains are user-defined, and are enumerated in the string format: "Archdomain #"
    Online Forums 1: {
      frequency0: string,
      frequency1: string,
      ...
      frequency4: string,
      purpose: text,
      
      // The "definition" field is sometimes present in general subdomains when the user has
      // chosen to define the name of their "other / additional" domain. E.g. if the archdomain
      // is 3D Virtual Worlds, and the user selects some "other" virtual world, they can choose
      // to name it as "Guild Wars 2," which is not listed in the survey-provided specific options
      definition: text
    },
    ...
    Online Forums 5: {
    ...
    }
  },

  ...

  Emails: {
  ...
  },

  Crossover: {
    // List of any subdomains that had "yes" answers in the crossover section, e.g.:
    Facebook: [string], // List of subdomains into which this Facebook account crossed over
    ...
    // Example of a general subdomain that might be in Crossover, with no defined name
    3D Virtual Worlds 3: [string],
    ...
    // Example of a general subdomain that might be in Crossover, with a user defined name
    Guild Wars 2: [string]
  }
}
```

_NOTE:_ Certain fields will not be recorded / present if they are not provided by the user. These include:

* All subdomain "purpose" text fields

* All subdomain frequency fields that are _higher_ than the indicated quantity of accounts. For example, if the user indicates that they only have 2 accounts, then _only_ frequency fields "frequency0" and "frequency1" will be present in the respective subdomain object.

* General subdomain "definition" text inputs
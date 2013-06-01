The survey collects responses according to the following pseudo-hierarchical data structure. We will begin by defining some terms:

**Archdomain:** any category of specific subdomains. E.g., the archdomain of "Facebook" is "Social Networks," and furthermore, the archdomain of generic "other Social Networks" is "Social Networks."

**Subdomain:** a specific domain within an archdomain. E.g. the subdomain "Xbox 360" is a member of archdomain "Digital Gaming Platforms."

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
      // There can be 0 <= n <= 5 frequency counters based on the user's response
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

    }
  }
}
```
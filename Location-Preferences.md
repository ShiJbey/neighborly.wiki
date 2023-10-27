# The Location Preference System

Neighborly does not model the exact location of characters, businesses, and residences within the simulated world. This was an intentional design choice. For data analysis, we must run the simulation multiple times and aggregate the result. In previous projects, modeling positions and movement took a significant chunk of time. Also, it added another layer of debugging. Finally, since we only model time in one-month increments, it did not make sense to spend time updating probabilistic positions.

To still allow characters to socialize with those who frequent the same locations, we added a "location frequenting" system. It gives characters a component that tracks the locations they tend to frequent within a month, and locations can track what characters frequent them within the month. We use this information to match characters within the `MeetNewPeopleSystem` that he's characters meet other people besides their family and coworkers.

But how do characters decide where they frequent? Well, there are two answers. First, some locations are added automatically. For example, the character's home and the business where they work are always frequented locations. Others are added using the location preference system. This system uses rules to calculate the probability score of a character frequenting that location. All the available locations in the settlement are added to a list and selected probabilistically, using their score as a selection weight.

Location preference rules are added to a character via the `AddLocationPreference` effect.

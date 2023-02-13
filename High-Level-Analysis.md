# High-Level Context Diagram
![Context Diagram Template (5)](https://user-images.githubusercontent.com/43869961/218537520-a7429a6d-98a1-4dca-abdb-60dc3e4e40be.jpg)


# User Personas

## Volunteers
Volunteers can use our app to discover on volunteer organizations and opportunities which they can join. They can create profiles that list their relevant information and achievements, in the form of badges. Volunteers will be able to subscribe to specific organizations that they are interested in. They can also message representatives from organizations as well as other volunteers. 
<table>
    <tr>
        <th>Name:</th>
        <td>Lisa</td>
    </tr>
    <tr>
        <th>Photo: </th>
        <td> <img src= "https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/blob/develop/images/wiki/userpersona_lisa.jpg" alt="Head shot of Lisa, our user persona">  </td>
    </tr>
    <tr>
        <th>Quote:</th>
        <td>“Empathy is something our world needs.”</td>
    </tr>
    <tr>
        <th>Occupation:</th>
        <td>Corporate Manager</td>
    </tr>
    <tr>
        <th>Age:</th>
        <td>42</td>
    </tr>
    <tr>
        <th>Goals:</th>
        <td>
            <ul>
                <li>To volunteer for a cause she is passionate about</li>
                <li>To socialize with others with similar interests</li>
           </ul>
       </td>
    </tr>
    <tr>
        <th>Obstacles:</th>
        <td>
            <ul>
                <li>Not enough time in the day</li>
                <li>Inflexible volunteer schedules</li>
                <li>She's not sure whether an organization has a real impact</li>
           </ul>
       </td>
    </tr>
</table>

<table>
    <tr>
        <th>Name:</th>
        <td>Oliver</td>
    </tr>
    <tr>
        <th>Photo:</th>
        <td><img src="https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/blob/develop/images/wiki/userpersona_oliver.jpg" alt="Head shot of Oliver, our user persona"></td>
    </tr>
    <tr>
        <th>Quote:</th>
        <td>“Contributing my efforts to helping other people is a great way to learn from the folks around you.”</td>
    </tr>
    <tr>
        <th>Occupation:</th>
        <td>Student</td>
    </tr>
    <tr>
        <th>Age:</th>
        <td>18</td>
    </tr>
    <tr>
        <th>Goals:</th>
        <td>
            <ul>
                <li>To build up experience and bolster his resume</li>
                <li>To complete a community service requirement</li>
           </ul>
       </td>
    </tr>
    <tr>
        <th>Obstacles:</th>
        <td>
            <ul>
                <li>Difficult to find opportunities that match with his interests and future goals</li>
           </ul>
       </td>
    </tr>
</table>

## Organizations
Organizations create profile pages to describe their mission and illustrate their impact to prospective volunteers. They can post volunteer opportunities on a job board, which volunteers will be able to sign up for. Alternatively, they can search for volunteers with skills and availability  that match their opportunities. They will also be able to communicate with volunteers via direct messaging.
<table>
    <tr>
        <th>Name:</th>
        <td>Miriam</td>
    </tr>
    <tr>
        <th>Photo:</th>
        <td><img src="https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/blob/develop/images/wiki/userpersona_miriam.jpg" alt="Head shot of Miriam, our user persona"></td>
    </tr>
    <tr>
        <th>Quote:</th>
        <td>“I recently had to open about 100 profiles to get the emails of volunteers!”</td>
    </tr>
    <tr>
        <th>Occupation:</th>
        <td>Volunteer Recruitment Coordinator</td>
    </tr>
    <tr>
        <th>Age:</th>
        <td>38</td>
    </tr>
    <tr>
        <th>Goals:</th>
        <td>
            <ul>
                <li>To match the skills of volunteers to the needs of her organization</li>
                <li>To communicate the impact of her organization to prospective volunteers</li>
                <li>To coordinate with incoming volunteers</li>
           </ul>
       </td>
    </tr>
    <tr>
        <th>Obstacles:</th>
        <td>
            <ul>
                <li>Volunteers who sign up may be unreliable</li>
                <li>Coordinating with groups of volunteers is cumbersome</li>
           </ul>
       </td>
    </tr>
</table>

## Administrator
Administrators will be responsible for moderating user-generated content to make sure it is line with VolunCHEER's rules. For example, for organizations to complete registration and create a profile page, they must be first approved by an admin. Inaccurate opportunity listings from a organization can be hidden pending review from an admin and eventually removed if necessary. Similarly, volunteer accounts that are deemed fraudulent can be hidden or removed, as well as feedback posts from users to organizations or vice versa that are reported.


<table>
    <tr>
        <th>Name:</th>
        <td>William</td>
    </tr>
    <tr>
        <th>Photo:</th>
        <td><img src="https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/blob/develop/images/wiki/userpersona_william.jpg" alt="Head shot of William, our user persona"></td>
    </tr>
    <tr>
        <th>Quote:</th>
        <td>“I get to make the world a better place by blocking content that’s not supposed to be online."</td>
    </tr>
    <tr>
        <th>Occupation:</th>
        <td>VolunCHEER Administrator</td>
    </tr>
    <tr>
        <th>Age:</th>
        <td>38</td>
    </tr>
    <tr>
        <th>Goals:</th>
        <td>
            <ul>
                <li>To remove user-generated content that does not meet guidelines</li>
                <li>To remove fraudulent users from the platform</li>
                <li>To keep VolunCHEER safe and trusted for users</li>
           </ul>
       </td>
    </tr>
    <tr>
        <th>Obstacles:</th>
        <td>
            <ul>
                <li>The sheer amount of content to manage</li>
                <li>Users may complain if process isn’t sufficiently transparent</li>
                <li>It can be unclear if users/content should be removed</li>
           </ul>
       </td>
    </tr>
</table>


# Epics

## [HIGH][Account Management](https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/issues/2) - Volunteer/Organization

Volunteers and organizations can create new accounts on our website by providing an email and password. Using this email and password, our users can login to their accounts, view their profile, and customize their profile; if they forget their password and/or username they can reset their information using the provided email.  

### Volunteer
- [As a volunteer, I want to be able to create an account so I can store my accomplishments and interact with organizations.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/8)
- [As a volunteer, I want to customize my profile so other users can learn more about me.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/7)
- [As a volunteer, I can remove my profile for good so I can cease participation in the application.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/21)
- [As a volunteer, I want to display the badges I receive for my previous accomplishments on my profile.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/22)
- [As a volunteer, I want to be able to login to my profile using my username (or email) and password so I can access my account.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/23)
- [As a volunteer, I want to be able to reset my account password via email if forgot my username and/or password so I can re-gain access to my account.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/24)


### Organization
- [As an organization, I want to be able to create an account with an organization name, email, and password.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/25)
- [As an organization, I want to login to my organization's account using my organization name (or email) and password.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/26)
- [As an organization, I want to reset my account password via email if I forgot my password so I can regain access to my account.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/27)
- [As an organization, I want to be able to customize my profile by providing more detailed information about our organization.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/28)

## [HIGH][Browse/Filter/Sign up for Opportunities](https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/issues/10) - Volunteer
- As a volunteer, I want to search and filter for specific opportunities based on organization, map location, charity rating and etc.
- As a volunteer, I want to sign up for specific opportunities.
- As a volunteer, I want to remove job i don’t like from filtered search results for good.
- As a volunteer, I want to read organization profiles.
- As a volunteer, I want to read volunteer opportunity descriptions to determine whether or not a particular opportunity is right for me.


## [HIGH][Manage Opportunities](https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/issues/15) - Organization
- As an organization, I want to post new volunteer opportunities as I create my profile.
- As an organization, I want to post new volunteer opportunities.
- As an organization, I want to update and delete posted volunteer opportunities.



## [HIGH][Messaging other Users](https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/issues/17) - Volunteers/Organization-High
### Volunteer
- As a volunteer, I want to be able to reach out to other volunteers and directly message them on the site
- As a volunteer, I want to be able to message a coordinator of an event that I signed up for
- As a volunteer, I want to be able to reach out to organizations that I follow by directly messaging them
- As a volunteer, I want to be able to view past conversations I had
- As a volunteer, I want to be able to be notified when someone has messaged me
- As a volunteer, I want to be able to delete a conversation
- As a volunteer, I want to be able to block a user from messaging me

### Organization
- As an organization, I want to be able to reach out to the volunteers who have signed up for an event I posted and coordinate with them directly on the app
- As an organization, I want to be able to view my previous conversations
- As an organization, I want to be able to delete a conversation
- As an organization, I want to be able to block a user from messaging me

## [MED][Engagement](https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/issues/16)- Organization/Volunteer

### Volunteer
Volunteers can follow and subscribe to organizations they like, and a curated newsletter will be sent.

- As a volunteer, I want to save opportunities I like and follow organizations I like.
- As a volunteer, I want to view the incoming volunteering events I signed up for (on a calendar?) on my profile page and set up reminders if necessary

### Organization
Organizations should be able to track the number of volunteer applications.

- As an organization, I want to view current opportunities that I have posted for volunteers to sign up for on my dashboard.
- As an organization, I can view a list of volunteers who have volunteered for us in order to track which volunteers are most engaged.
- As an organization, I can break down that information further and view details of each volunteer–when they volunteered, how long, feedback associated with them.


## [MED][Provide Feedback](https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/issues/18) - Organization/Volunteer
The organization will be able to leave a rating and comments for the volunteer for the service they provided. The volunteer will be able to provide the same feedback for the organization about the event.
### Volunteer
- As a volunteer, I want to be able to provide ratings for the event held by the organization.
- As a volunteer, I want to be able to also provide feedback on the event and the organization.

### Organization
- As an organization, I want to be able to review the volunteers based on a rating out of 5.
- As an organization, I want to be able to provide comments and suggestions for the assistance they provide.


## [MED][Tracking Hours](https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/issues/20) - Volunteer
- As a volunteer, I can see how many hours I've logged per organization to verify/fulfill an hours requirement.

## [LOW][Account Management](https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/issues/12) - Administrator
- As an administrator, I want to manage organization profiles and posted opportunities and user profiles.
- As an administrator, I want to be able to verify whether certain accounts are fraudulent and ban them.
- As an administrator, I want to be able to grant organization-verified status.

## [LOW][Content Moderation](https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/issues/19) - Administrator
The administrator will be able to moderate the comment received from both the volunteer and organization.
- As an administrator, I should be able to view all ratings and feedback provided by the organizations and volunteers.
- As an administrator, I want to be able to review any feedback reported by the users (organization and volunteers).

## [LOW][Data Collection](https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/issues/13) - Administrator
- As an account manager, I want to collect user data and behavior including but not limited to click tracking.

## [LOW][Tech Support](https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/issues/14) - Administrator
- As an administrator, I want to provide technical support to needed organizations and volunteers.

## [LOW][Nice to Haves](https://github.com/gcivil-nyu-org/INET-Monday-Spring2023-Team-2/issues/9) - Organization/Volunteer
- Donation function.
- Lectures and tutorials on social connections.
- As an organization, I want to read volunteer profiles and potentially search for volunteers.
- Scrap actual existing job description from other websites.
- Login with LinkedIn, Google and etc.
- Parsing Resume.
- User click tracking buttons.

## [Activity Diagram for the Account Management Epic]:
![Activity Diagram](https://user-images.githubusercontent.com/42898661/218558140-e4fcca4d-bf61-4d7d-8e8b-4f6ef8178745.jpg)

![Activity Diagram-2](https://user-images.githubusercontent.com/42898661/218558162-ac8a617d-e2ad-434f-8dfc-7095aee8bc67.jpg)


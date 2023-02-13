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

## Account Management - Volunteer/Organization

Volunteers and organizations can create new accounts on our website by providing an email and password. Using this email and password, our users can login to their accounts, view their profile, and customize their profile; if they forget their password and/or username they can reset their information using the provided email.  

- [As a volunteer, I want to be able to create an account so I can store my accomplishments and interact with organizations.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/8)
- [As a volunteer, I want to customize my profile so other users can learn more about me.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/7)
- [As a volunteer, I can remove my profile for good so I can cease participation in the application.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/21)
- [As a volunteer, I want to display the badges I receive for my previous accomplishments on my profile.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/22)
- [As a volunteer, I want to be able to login to my profile using my username (or email) and password so I can access my account.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/23)
- [As a volunteer, I want to be able to reset my account password via email if forgot my username and/or password so I can re-gain access to my account.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/24)

  ---  

- [As an organization, I want to be able to create an account with an organization name, email, and password.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/25)
- [As an organization, I want to login to my organization's account using my organization name (or email) and password.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/26)
- [As an organization, I want to reset my account password via email if I forgot my password so I can regain access to my account.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/27)
- [As an organization, I want to be able to customize my profile by providing more detailed information about our organization.](https://github.com/gcivil-nyu-org/inet-monday-spring2023-team-2/issues/28)




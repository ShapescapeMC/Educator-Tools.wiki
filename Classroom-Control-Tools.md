# 🎓 Classroom Control Tools

These tools help you maintain focus, manage classroom behavior, and create structured learning experiences.

---

## Overview

Classroom Control Tools give you ways to get students' attention, manage movement, track time, handle assignments, and personalize the student experience. These are your digital classroom management assistants.

## Quick Reference

| Tool | What It Does | When to Use It |
|------|--------------|----------------|
| **Focus Mode** | Dim screens and show a message | Need everyone's attention, giving instructions |
| **Lock Players** | Limit where students can move | Keep students in activity area, guided tours |
| **Timer** | Visual countdown for activities | Timed challenges, activity transitions, time management |
| **Assignments** | Create and collect student work | Projects, written reflections, building challenges |
| **Custom Nicknames** | Let students choose display names | Personalization, classroom community, preferred names |

---

## 👁️ Focus Mode

### What it does
Dims students' screens, shows them your message, and prevents them from moving or interacting with the world. Think of it as the "eyes on me" button.

### When to use it
- **Getting attention:** Need everyone to stop and listen
- **Giving instructions:** Explain the next activity while everyone's focused
- **Transitions:** Moving between activities and need everyone ready
- **Important announcements:** Critical information everyone needs to hear
- **Screen breaks:** Pause gameplay for a discussion or demonstration

### How to use it

#### Turn On Focus Mode for Everyone

1. Right-click the **Educator Toolbox** in your hotbar
2. Click **Focus Mode**
3. Type your message (example: "Please look at the board" or "Pause and listen")
4. Click **Disable Globally** (despite the name, this button toggles between ON and OFF)
5. Toggle to **Enable**

**What students see:**
- Screen dims/darkens completely
- Your message appears in the center
- They can't move, build, or interact
- They can still see chat (Minecraft limitation)

![Focus Mode active on student screen](images/focus-mode-student-view.png)

#### Turn Off Focus Mode

1. Right-click the **Educator Toolbox** in your hotbar
2. Click **Focus Mode**
3. Click **Disable Globally**

**What happens:** Students instantly return to exactly where they were before Focus Mode activated. Their gamemode, position, and state are restored.

#### Focus Mode for Specific Students or Teams

1. Right-click the **Educator Toolbox** in your hotbar
2. Click **Focus Mode**
3. Click **Select Team** (or Select Player)
4. Choose the team or individual student
5. Configure the message
6. Toggle Focus Mode ON/OFF for just that group

![Focus Mode interface](images/focus-mode-interface.png)

### Focus Mode Features

✅ **Students become invulnerable** - Can't take damage while focused
✅ **Students can't move** - Completely frozen in place
✅ **Teachers are never affected** - Focus Mode never activates on teachers
✅ **Works on offline players** - If you enable it for someone offline, they'll see it when they rejoin
✅ **Restores previous state** - When disabled, students return to their exact previous condition

**💡 Tips:**
- Keep messages short and clear (students can't take notes while frozen)
- Use Focus Mode before explaining complex instructions
- Great for stopping the class quickly in an emergency
- Can be used as a "pause button" for the whole class
- Students offline when you enable it will see Focus Mode when they rejoin

**⚠️ Limitation:** Chat cannot be disabled during Focus Mode (Minecraft limitation), so students can still send messages.

![Focus Mode demonstration](gifs/focus-mode-toggle-demo.gif)

---

## 🔒 Lock Players

### What it does
Creates an invisible boundary that prevents students from moving beyond a certain area. Students stay within the zone you define.

### When to use it
- **Keep students in activity area:** Prevent wandering during focused tasks
- **Guided tours:** Keep the class together as you move around
- **Restrict exploration:** Confine students to a specific build site or lesson area
- **Safety boundaries:** Keep students away from dangerous or unfinished areas
- **Follow the teacher:** Students automatically stay near you as you move

### Lock Modes

#### Center Mode (Fixed Location)
Sets a specific spot as the center of a circle. Students can move freely within the radius but can't leave the area.

**When to use it:** Building projects, confined activities, keeping students in one location.

#### Player Mode (Follow Mode)
The boundary follows a specific player (usually you, the teacher). Students must stay within radius of that player as they move.

**When to use it:** Guided tours, walking lessons, keeping the class together while moving.

### How to use it

#### Create a New Lock

1. Right-click the **Educator Toolbox** in your hotbar
2. Click **Lock Players**
3. Click **Add a New Lock**
4. **Choose who to lock:**
   - Single student
   - Team
   - Multiple teams
5. **Set the radius** (how far they can move from center):
   - Example: 10 blocks, 20 blocks, 50 blocks
6. **Choose lock mode:**
   - **Center Mode** - Fixed location (students can't leave the area)
   - **Player Mode** - Follows a player (students move with the player)
7. **Configure options:**
   - **Teleport to Center** - Send students back if they try to leave (recommended ON)
   - **Show Boundaries** - Display the edge of the area when students get close (recommended ON)
   - **Show Lock Message** - Display a warning when students try to leave (recommended ON)
8. Confirm the lock

#### View and Remove Locks

1. Right-click the **Educator Toolbox** in your hotbar
2. Click **Lock Players**
3. Click **View Blocked Teams**
4. Select the lock to view details or remove it

![Lock Players interface](images/lock-players-interface.png)

### Lock Settings Explained

**Radius:**
- Distance in blocks students can move from the center
- Example: Radius of 20 = students can move 20 blocks in any direction
- Larger radius = more freedom to explore

**Teleport to Center:**
- **ON:** Students are automatically sent back if they reach the boundary
- **OFF:** Students are stopped at the boundary but not teleported
- **Recommended:** ON (smoother experience)

**Show Boundaries:**
- **ON:** Particles appear at the edge when students get close
- **OFF:** No visual indication of the boundary
- **Recommended:** ON (helps students know the limits)

**Show Lock Message:**
- **ON:** Chat message appears when students try to leave
- **OFF:** No message, students just can't leave
- **Recommended:** ON (explains why they can't move)

**💡 Tips:**
- Use **Center Mode** for building activities in one spot
- Use **Player Mode** to keep the class together during tours
- Set **Teleport to Center ON** to prevent students from getting stuck at the edge
- Locks work on offline players - if someone logs in while locked, the lock applies to them

**Example uses:**
- **Building competition:** Lock all students to their own plots with Center Mode
- **Museum tour:** Lock students in Player Mode following you through the exhibit
- **Resource gathering:** Lock students to a specific forest or mining area

![Lock Players demonstration](gifs/lock-players-demo.gif)

---

## ⏰ Timer

### What it does
Creates a visible countdown timer that all students can see. Shows on their screens and (optionally) as a physical object in the world.

### When to use it
- **Timed activities:** Give students a specific amount of time to complete tasks
- **Transition management:** Count down to the end of an activity
- **Building challenges:** Time-limited building competitions
- **Testing:** Timed quizzes or assessments
- **Focus periods:** Sustained work time with a visible endpoint

### How to use it

#### Create a Timer

1. Right-click the **Educator Toolbox** in your hotbar
2. Click **Timer**
3. Click **Create**
4. **Set the duration:**
   - Choose a preset time (5 min, 10 min, 15 min, etc.)
   - Or set a custom time
5. The timer is created but not started yet

#### Control the Timer

Once created, you have these controls:

- **Start** - Begin the countdown
- **Pause** - Temporarily stop the timer (can resume with Start)
- **Edit** - Change the time remaining
- **Reset** - Return to the original starting time
- **Delete** - Remove the timer completely
- **Hide Timer Entity** - Make the physical world object invisible (Boss Bar still shows)

![Timer controls](images/timer-controls.png)

### How Students See the Timer

**Boss Bar (Top of Screen):**
- Appears at the very top of the screen
- Shows time remaining
- Visible to all students at all times
- Example: "⏰ Time Remaining: 04:32"

**Timer Entity (In World):**
- Physical floating timer object
- Can be placed anywhere in the world
- Shows the same countdown
- Can be hidden if you only want the Boss Bar

![Timer display on student screen](images/timer-display.png)

**💡 Tips:**
- The Boss Bar is always visible, so students can't miss it
- Use **Hide Timer Entity** if you don't want a physical object in the world
- **Edit** lets you add or remove time if you need to adjust mid-activity
- **Pause** is great for unexpected interruptions
- Only one timer can be active at a time
- Students can't interact with or break the timer entity

**Example uses:**
- "You have 10 minutes to build a house"
- "5 minutes until we gather back here"
- "30 seconds remaining in the challenge!"

![Timer countdown demonstration](gifs/timer-demo.gif)

---

## 📋 Assignments

### What it does
Creates structured assignments that students can submit with text responses and location markers. You can review submissions and track completion.

### When to use it
- **Building projects:** Students submit their builds with descriptions
- **Written reflections:** Collect text responses to prompts or questions
- **Scavenger hunts:** Students find locations and submit them
- **Progress check-ins:** Quick status updates from students
- **Exit tickets:** End-of-class reflections or summaries

### Teacher Interface

#### Create an Assignment

1. Right-click the **Educator Toolbox** in your hotbar
2. Click **Assignments**
3. Click **Create Assignment**
4. Fill in assignment details:
   - **Name** - Assignment title (example: "Build a Medieval Castle")
   - **Description** - Detailed instructions for students
   - **Icon** - Choose a visual symbol (Iron Axe, Clownfish, Diamond, Egg, or Potato)
   - **Notify Students** - Toggle ON to send a chat notification when you create it
5. Click **Create**

![Create assignment interface](images/create-assignment.png)

#### View Active Assignments

1. Right-click the **Educator Toolbox** in your hotbar
2. Click **Assignments**
3. Click **Active Assignments**
4. Select an assignment to view submissions

**What you see:**
- List of all students who have submitted
- Each student's text response
- Location coordinates where they submitted (you can teleport there)
- Timestamp of submission

#### Viewing a Submission

When viewing a specific assignment:
1. Click on a student's name to see their submission
2. Read their text response
3. Click **Teleport to Location** to visit where they submitted from
4. Review their work

#### Complete an Assignment

When the assignment deadline has passed or everyone has submitted:

1. Open the assignment
2. Click **Complete Assignment**
3. Confirm

**What happens:**
- Assignment moves to **Completed Assignments**
- Students can no longer submit or edit submissions
- You can still view all submissions

#### View Completed Assignments

1. Right-click the **Educator Toolbox** in your hotbar
2. Click **Assignments**
3. Click **Completed Assignments**
4. Select an assignment to review past submissions

### Student Interface

Students see a simplified view of assignments.

#### View Assignments

1. Open the **Educator Toolbox** (students have access to this in their inventory)
2. Click **Assignments**
3. See a list of all active assignments

#### Submit an Assignment

1. Open **Assignments**
2. Select the assignment to submit
3. Fill in the text field with their response
4. Click **Submit**

**What gets recorded:**
- The student's text response
- Their current location (coordinates)
- Timestamp of submission

#### Check Submission Status

Students can see if they've submitted an assignment, but they cannot view their actual submission after submitting it.

![Student assignment view](images/student-assignment-view.png)

**💡 Tips:**
- Use **Notify Students** when creating assignments so everyone knows immediately
- **Teleport to Location** is perfect for reviewing building projects
- Create a clear description so students know exactly what to submit
- Complete assignments to prevent late submissions
- Icons help students quickly identify assignments visually

**Example assignments:**
- "Build a house and describe your design choices"
- "Find a biome we haven't visited and report its coordinates"
- "Write a reflection on what you learned today"
- "Create a mathematical structure and explain the geometry"

![Assignment workflow demonstration](gifs/assignment-demo.gif)

---

## 🏷️ Custom Nicknames

### What it does
Allows students to set personalized display names (nicknames) that appear instead of their Minecraft usernames. Teachers can approve, manage, and control the system.

### When to use it
- **Personalization:** Let students choose how they're addressed
- **Preferred names:** Students can use their preferred names instead of usernames
- **Classroom community:** Build identity and belonging
- **Creative expression:** Students can choose fun, appropriate nicknames
- **Role-play:** Students can take on character names for educational scenarios

### Teacher Settings

#### Configure Nickname System

1. Right-click the **Educator Toolbox** in your hotbar
2. Click **Custom Nicknames**
3. Click **Nickname Settings**
4. Configure options:

**System Control:**
- **Nicknames Enabled** - Turn the entire system on or off
- **Prompt on Join** - Ask students to set a nickname when they join the world
  - **OFF** - Only teachers can set nicknames
  - **ON** - Students can set their own nicknames
- **Require Approval** - Teacher must approve all student nickname requests
- **Allow Custom Colors** - Students can choose colors for their nicknames
- **Custom Leave/Join Messages** - Show personalized messages when students join/leave

![Nickname settings](images/nickname-settings.png)

### Managing Student Nicknames

#### Set Nicknames for Students (Teacher Control)

1. Right-click the **Educator Toolbox** in your hotbar
2. Click **Custom Nicknames**
3. Click **Edit Player Nicknames**
4. Select the student
5. Enter the desired nickname (leave empty to remove nickname)
6. Choose a color
7. Confirm

**Teacher nicknames:** Take effect immediately, no approval needed.

#### Approve Nickname Requests

When **Require Approval** is enabled, student nickname changes must be approved:

1. Right-click the **Educator Toolbox** in your hotbar
2. Click **Custom Nicknames**
3. Click **Approval Queue**
4. Review pending requests
5. **Check the box** next to requests you approve
6. **Uncheck the box** next to requests you deny
7. Click **Submit**

Students receive notifications when their nicknames are approved or denied.

![Approval queue](images/nickname-approval-queue.png)

### Student Experience

#### Setting a Nickname (Student)

**If "Prompt on Join" is ON:**
1. Join the world
2. Nickname prompt appears automatically
3. Enter desired nickname
4. Choose color (if allowed)
5. Submit

**If nickname is pending approval:**
- Student sees "Waiting for approval" message
- Receives notification when approved or denied

**If "Prompt on Join" is OFF:**
- Students cannot set their own nicknames
- Only teachers can assign nicknames

#### Nickname Display

Once approved/set, nicknames:
- Replace the default Minecraft username everywhere
- Appear in chat, on player nametags, in menus
- Show in custom colors (if enabled)

**Join/Leave Messages:**
When custom messages are enabled:
- Join: `[Nickname] joined the game (was [Original Name])`
- Leave: `[Nickname] left the game (was [Original Name])`

![Nickname display in game](images/nickname-display.png)

### Configuration Examples

**Strict Control (Teacher Only):**
- Nicknames Enabled: **ON**
- Prompt on Join: **OFF**
- Require Approval: **N/A** (students can't request)
- Teachers assign all nicknames manually

**Student Choice with Approval:**
- Nicknames Enabled: **ON**
- Prompt on Join: **ON**
- Require Approval: **ON**
- Allow Custom Colors: **ON** (optional)
- Students request, teachers approve

**Full Student Freedom:**
- Nicknames Enabled: **ON**
- Prompt on Join: **ON**
- Require Approval: **OFF**
- Allow Custom Colors: **ON**
- Students set nicknames instantly without approval

**💡 Tips:**
- Start with **Require Approval ON** to maintain control over appropriate names
- Use nicknames to respect preferred names and pronouns
- **Allow Custom Colors** adds personalization but can be distracting (your choice)
- Nicknames persist across sessions - students don't need to re-enter them
- Teachers can change any student's nickname at any time
- To remove a nickname, just leave the field empty when editing

**Example uses:**
- Let students choose fantasy character names for a medieval history lesson
- Use preferred names or shortened versions of long usernames
- Create themed nicknames for role-playing scenarios
- Respect student identity by using their chosen names

![Nickname approval demonstration](gifs/nickname-approval-demo.gif)

---

## Related Tools

These classroom control tools work well together:

- Use **Focus Mode** before explaining a **Timer**-based activity
- **Lock Players** to keep students in an area while working on an **Assignment**
- Use **Custom Nicknames** to personalize the **Assignment** submission experience

---

## Next Steps

- **[Student Management Tools](Student-Management-Tools)** - Teleport, Teams, Inventory
- **[World Management Tools](World-Management-Tools)** - Time, Weather, Settings
- **[All Features Guide](Educator-Toolbox)** - Complete tool reference

**Need Help?** Check the [FAQ and Troubleshooting](FAQ-and-Troubleshooting) page.

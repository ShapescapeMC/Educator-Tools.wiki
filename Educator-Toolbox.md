# Educator Toolbox

The Educator Toolbox is the central hub for all classroom management tools in Educator Tools. This comprehensive guide covers all available features and their usage.

## Accessing the Educator Toolbox

The Educator Toolbox is accessed via a special in-game item:

- Right-click or interact with the **Educator Toolbox** item in your hotbar to open the main menu

## Features Overview

The Educator Toolbox contains the following tools:

- [Teleport](#teleport)
- [Gamemode](#gamemode)
- [Manage Health](#manage-health)
- [Assignments](#assignments)
- [Focus Mode](#focus-mode)
- [Lock Players](#lock-players)
- [Timer](#timer)
- [Teams Management](#teams-management)
- [Inventory Management](#inventory-management)
- [World Management](#world-management)

## Teleport

Teachers can instantly move students to maintain control during lessons.

### Prerequisites

**Minimum Players Required**: This tool requires at least 2 players to be online in the world.

### How to Use

1. Select **Teleport** from the main menu
2. Choose the subject (who to teleport)
3. Choose the target (where to teleport them)
4. Click **Teleport** to execute

### Teleportation Options

- **Individual Players** → Select specific players to teleport
- **Teams** → Move entire teams at once
- **All Players** → Move everyone simultaneously

## Gamemode

Quickly change game modes for students, teams, or yourself.

### Available Game Modes

- **Survival** → Players gather resources and face challenges
- **Creative** → Players have unlimited resources and free building
- **Adventure** → Players explore but cannot modify blocks
- **Spectator** → Players can observe but cannot interact with the world

### How to Use

1. Select **Gamemode** from the main menu
2. Choose the target (player or team)
3. Select the desired game mode
4. Confirm the change

## Manage Health

Control player health, effects, and damage settings for individuals or teams.

### Health Management Options

#### Actions

- **Heal** → Restore full health to selected players
- **Clear Effects** → Remove all positive and negative effects
- **Reset** → Reset all health settings to default

#### Settings

- **Enable Damage** → Toggle ability to take damage
- **Enable Hunger** → Toggle hunger functionality
- **Enable Effect Immunity** → Prevent players from receiving any effects (including positive ones)

### How to Use

1. Select **Manage Health** from the main menu
2. Choose the target (player or team)
3. Select the desired action or access **Settings** to modify damage/hunger rules

## Assignments

A comprehensive assignment system with separate teacher and student interfaces.

### Teacher View

#### Creating Assignments

1. Select **Assignments** from the main menu
2. Click **Create Assignment**
3. Fill in the assignment details:
   - **Name** → Assignment title
   - **Description** → Detailed instructions
   - **Icon** → Visual identifier (Iron Axe, Clownfish, Diamond, Egg, or Potato)
   - **Notify Students** → Send chat notification when created

#### Managing Assignments

- **Active Assignments** → View ongoing assignments and their submissions
- **Completed Assignments** → View finished assignments
- **Complete Assignment** → Mark an assignment as finished (blocks new submissions)

#### Viewing Submissions

When viewing an active assignment:

- See all student submissions with text and location data
- Teleport to submission locations for review
- Complete the assignment to prevent further submissions

### Student View

Students see a simplified interface:

- **Assignment List** → View all active assignments
- **Submit Work** → Create submissions with text and current location
- **Submission Status** → Know if they've submitted but cannot view their submissions

## Focus Mode

Disable player screens with custom messages for classroom attention management.

### Features

- **Screen Overlay** → Darkens player screens completely
- **Custom Message** → Display instructional text
- **Player Protection** → Focused players become invulnerable and immobilized
- **State Restoration** → When Focus Mode is disabled, all player states (gamemode, position, etc.) are restored to their previous values
- **Teacher Immunity** → Teachers are never affected by Focus Mode
- **Chat Limitation** → Note that chat cannot be disabled due to Minecraft limitations
- **Offline Player Support** → Focus Mode settings can be applied to and managed for offline players

### Focus Mode Management

- **Global Disable** → Instantly disable Focus Mode for all players, including offline players
- **Individual Control** → Enable/disable Focus Mode for specific teams or players
- **Persistent Settings** → Focus Mode settings persist for offline players and apply when they reconnect

### How to Use

1. Select **Focus Mode** from the main menu
2. Choose between:
   - **Disable Globally** → Affect all players (including offline)
   - **Select Team** → Target specific teams or players
3. Configure the focus message
4. Toggle Focus Mode on/off as needed

**Note**: When Focus Mode is disabled, all affected players automatically return to their previous state before Focus Mode was activated.

## Lock Players

Control where players can move by setting movement boundaries.

### Features

- **Offline Player Support** → Lock settings can be applied to offline players and will take effect when they reconnect
- **Persistent Boundaries** → Lock settings remain active for offline players

### Lock Modes

#### Center Mode (Fixed Location)

- Set a specific world location as the center
- Players can only move within the defined radius
- Area remains fixed in place

#### Player Mode (Follow Mode)

- Lock area follows a designated player (usually the teacher)
- Students stay within radius of the moving center
- Useful for guided activities

### Settings

- **Radius** → Distance players can move from center
- **Teleport to Center** → Return players to center when they exceed boundaries
- **Show Boundaries** → Display area limits when players approach the edge
- **Show Lock Message** → Display warning when players try to leave the area

### How to Use

1. Select **Lock Players** from the main menu
2. Choose **Add a New Lock** or **View Blocked Teams**
3. Configure lock settings:
   - Select the team or player to lock (including offline players)
   - Set the radius
   - Choose lock mode (Center or Player)
   - Configure boundary and teleport options

## Timer

Create visible countdown timers for structured classroom activities.

### Timer Features

- **Boss Bar Display** → Timer appears at the top of all player screens
- **World Entity** → Physical timer object visible in the game world
- **Flexible Duration** → Set custom countdown times
- **Multiple Controls** → Start, pause, reset, edit, and delete timers

### How to Use

1. Select **Timer** from the main menu
2. Click **Create** to set up a new timer
3. Choose or set duration
4. Use timer controls:
   - **Start** → Begin countdown
   - **Edit** → Modify time remaining
   - **Reset** → Restart with original duration
   - **Delete** → Remove timer
   - **Hide Timer Entity** → Make world object invisible while keeping Boss Bar active

## Teams Management

Organize players into groups for better classroom management.

### Default Teams

- **All Players** → Every player in the world
- **Teachers** → Manually designated teaching staff
- **Students** → All players not in the Teachers team

### Custom Teams

Create new teams with:

- **Team Name** → Custom identifier
- **Description** → Team purpose or details
- **Icon** → Visual identifier (Iron Axe, Clownfish, Diamond, Egg, or Potato)

### Team Operations

- **Create Team** → Make new custom teams
- **Delete Team** → Remove existing teams
- **Edit Team** → Modify team properties
- **Manage Players** → Add or remove team members

### How to Use

1. Select **Teams Management** from the main menu
2. Choose the desired operation
3. Follow prompts to create, edit, or manage teams

## Inventory Management

Control and manipulate player inventories across teams or individuals.

### Prerequisites

**Minimum Players Required**: This tool requires at least 2 players to be online in the world for copy operations.

### Available Operations

- **Copy Inventory** → Transfer complete inventory from one player/team to another
- **Copy Hotbar** → Transfer only hotbar items (first 9 slots)
- **Copy Item** → Transfer a specific item from inventory
- **Clear Inventory** → Remove all items from player inventories

### How to Use

1. Select **Inventory Management** from the main menu
2. Choose the operation type
3. Select source and target (for copy operations)
4. For **Copy Item**, specify which item to transfer
5. Confirm the action

## World Management

Control world settings and environmental conditions.

### World Settings

Toggle game rules without commands:

- **Mob Spawning** → Enable/disable creature spawning
- **Keep Inventory** → Retain items on death
- **Daylight Cycle** → Enable/disable day/night progression
- **Weather Cycle** → Enable/disable weather changes
- **Immediate Respawn** → Skip death screen
- **Command Blocks** → Enable/disable command block functionality
- **World Damage** → Enable/disable environmental damage
- **Difficulty** → Set world difficulty (Peaceful, Easy, Normal, Hard)

### Environment Settings

#### Daytime Settings

- **Select Daytime** → Choose specific time (Day, Night, Noon, Midnight, Sunrise, Sunset)
- **Daytime Cycle** → Toggle day/night progression

#### Weather Settings

- **Select Weather** → Set weather type (Clear, Rain, Thunder)
- **Weather Cycle** → Toggle weather changes

#### Quick Actions

- **Always Day** → Set time to noon and disable day/weather cycles

### How to Use

1. Select **World Management** from the main menu
2. Choose between **World Settings** or **Environment**
3. Configure desired settings using toggles and selectors
4. Changes apply immediately to the world

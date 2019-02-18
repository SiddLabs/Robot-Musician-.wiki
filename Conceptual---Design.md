# Use case diagram to represent the above system ⬇️ 

![system](https://github.com/SiddLabs/Robot-Musician-/blob/master/Screen%20Shot%202019-02-19%20at%203.15.01%20AM.png?raw=true)

## User Interaction - System Behaviour 

1) Power On the 

S.no | User Action (Use Case) | Macine Response ( Subfunction )
-----|-------------|----------------
1)|Starting the machine|Switch completes the circuit
 | |user press switch on key |Energy starts flowing
| | |Display "Power on"
2)|Make Selection from Tune Library |flow of Signal
| |user chooses tune |digital input
| |user selects tune|Display "tune selected_tunename"
3)|State Change| Signal acknoldgement takes place
| |User presses play key|Beep sound notification ( indicates tune started playing )
4)| State Change | Remote Control passes IR Signal
| |user press next tune key| Displays name of next tune
| |User selects tune| a tune gets selected
| | | Next tune starts playing
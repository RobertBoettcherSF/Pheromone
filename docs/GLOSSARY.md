# Glossary

Each term means the same thing in data, code and UI.

| Term | Meaning |
|---|---|
| Tick | One fixed simulation step (10 per second at 1x speed). |
| Seed | Number that fixes the random generator, so a run can be repeated exactly. |
| Surface | Top-down layer above ground. |
| Nest | Side-view underground layer of one colony. |
| Entrance | Tile that links the Surface to a Nest. |
| Colony | One queen and all her ants. v1 has Amber (player) and Slate (rival). |
| Queen | Ant that lays eggs; the colony is lost when she dies. |
| Worker | Role that forages, digs and nurses. |
| Guard | Role that patrols and fights, with a stronger bite. |
| Founder | Winged role that leaves to found a new nest (after v1). |
| Role mix | Three sliders (Worker, Guard, Founder) that sum to 100%. |
| Scent | Value 0-255 per Surface tile and colony; kinds are Food and Alarm. |
| Evaporation | Fixed amount of scent lost per tile each tick. |
| Scent reserve | How much scent the possessed ant can still lay (0-100). |
| Possessed ant | The single ant the player controls in Play mode. |
| Rally | Command that makes 5, 10 or all nearby own ants follow the possessed ant. |
| Food store | Food units kept in Nest storage chambers. |
| Hunter | Large roaming predator; needs several ants to kill, then becomes food. |
| Sand trap | Hidden Surface tile that swallows a lone ant (after v1). |

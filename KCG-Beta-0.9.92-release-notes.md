# KCG Beta 0.9.92

Korea Campaign Generator is a squadron campaign for *Korea. IL-2 Series*. It writes your missions, reads the game's flight log and keeps your squadron's records, from June 1950 to July 1953.

These notes cover everything since Beta 0.9.66.

## New

- **Fighters on alert.** On UN missions, two to four F-51s sit alert, or F-80s when the field is Kimpo. Call the air controller on the radio and ask for air support: they appear about 10 miles from you and cover you. On a ground-attack mission, call from near the target and they attack it too, unless enemy aircraft are close. One call per mission.
- **Practice landings (F-51D).** Five takeoffs and landings, alone in the pattern. Touch and go or full stop, the tower keeps count. Go-arounds are free.
- **Orientation flight (F-51D, F-80C and F-84E).** Take your newest replacement to Seoul, up to the lines, just across them and home along the front. Small targets stand beyond the line, and he holds formation until you order him to attack. In the F-84E you also meet four B-29s and practice close escort for about five minutes.
- **Front line patrol (F-51D).** Fifteen minutes up and down your own side of the front, about five miles behind it. Yaks, and La-11s from mid-November 1950, come over about nine times in ten, and the controller calls them. Any Mustang squadron can pick it. The 47th FBS draws it for about one mission in four from October 1950 through January 1951.
- **More Yaks for the 47th FBS.** From October 1950 through January 1951, propeller fighters turn up on about half of its jobs, ground attack and armed recon included. They come over the target or catch you on the way home.
- **47th FBS.** A made-up F-51D squadron, from October 1950 to August 1952. It starts at K-13 Suwon and spends six weeks at K-24 Pyongyang (October 22 to December 3, 1950) before the Chinese push everyone south. From March 1951 it flies from K-45 Yoju, then K-46 Hoengsong. Set the start date to 1951-03-01 to skip the first winter.
- **247th FBS "Kingfishers".** A made-up F-80C fighter-bomber squadron, callsign King: K-55 Osan from December 1950, then K-13 Suwon from May 1951 to the end of the war. It flies from K-41 Chungju while the enemy holds Osan in early 1951.
- **447th FBS "Thunder Hogs".** A made-up F-84E fighter-bomber squadron, callsign Zebra, at K-55 Osan from April 1951 to the end of the war. About four in ten of its missions are close escort of B-29s, until the bombers went over to night raids at the end of October 1951.

## Improved

- Wingmen join up with wide spacing and close in about a minute after the flight is together, to prevent collisions after takeoff.
- F-51D missions have lighter wind near the ground, almost straight down the runway, and the briefing says which runway to land on.
- F-80C strikes carry 500 lb bombs, rockets and full tip tanks out to about 210 miles from base. Before, anything past about 125 miles switched to the long-range load. F-80s on alert at Kimpo carry the same load when there is a ground target.
- F-84E squadrons now get Sabre high cover on B-29 escorts where MiGs are expected, like the F-80Cs.
- F-51D squadrons on attacker escort now only escort other F-51Ds, at a speed they can hold together.

## Fixed

- **Wingmen who would not dogfight.** On patrols, sweeps, escorts and interceptions they had no order to attack and mostly held formation. They are now ordered in when enemy aircraft come within about 6 miles of you (7 in a jet), and called back when the sky is clear. On ground-attack jobs they get that order once you have left the target; over the target, order them onto fighters over the radio as before.
- Enemy fighters could stop fighting and fly in circles after losing a man, or when it was time to go home.
- Mustangs could meet MiGs north of Pyongyang before the MiGs had entered the war in November 1950.
- Starting a second campaign with the same pilot name and squadron wrote over the first one. Both are kept now.
- **B-29s circling at the rendezvous or over the target.** The bombers now start in the box formation of the game's own B-29 mission, and the leader no longer waits for his wingmen. They come over the rendezvous about when you do and go straight on, so be on time. They get the order to bomb nine miles out instead of over the target, and turn for home once they are past it.
- The air controller never answered, because there was no radar station in the mission.
- Withdrawal cover: the aircraft you were meeting, and the enemy behind them, could be gone before you arrived. They now launch by your distance from the rendezvous, and wait there up to eight minutes.
- Ground-attack missions no longer come with a low overcast. Wingmen could circle inside the cloud and bring their bombs home.
- Enemy guns, trucks and troops could be placed in rivers or the sea. KCG now carries a map of the water and keeps them on dry land.
- Close air support: Mosquito could leave and land before you reached him. He now comes up as you approach and circles the contact point until you arrive.

## Install

1. Install [Python 3 for Windows](https://www.python.org/downloads/) and tick "Add python.exe to PATH".
2. Download `KCG-Beta-0.9.92.zip` below and unzip it anywhere.
3. Double-click `Start KCG.bat`.

**Updating:** close KCG, then unzip over your old copy and replace the files. Your campaigns are in `Documents\KCG` and are not touched. Generate a new mission to see the changes, because one already waiting stays as it was.

## Known issues

- The alert flight, both practice flights, the new withdrawal timing, the new B-29 orders, the front line patrol, the wingmen's new air combat orders and flying from K-24 Pyongyang have passed KCG's own checks but need testing in the game. Please report how they go.
- Fast travel is still new. If you skip ahead on an interception, the raid can be a few minutes behind you.
- Recon prints near the coast can show water where there is land. Only the picture is wrong, not the mission.
- The 47th, 247th and 447th FBS fly in the game's standard skins; their own squadron skins are not in this download.
- Co-op is a first version: UN side only, with no campaign records.

## Reporting a problem

Please include the mission number from Missions > KCG and the date of the flight log.

Water map: data © OpenStreetMap contributors, under the [Open Database License](https://www.openstreetmap.org/copyright).

*KCG is a fan project. It is not made or endorsed by the developers of the game. Period photographs are public domain U.S. Air Force photographs; the Air Force does not endorse KCG.*

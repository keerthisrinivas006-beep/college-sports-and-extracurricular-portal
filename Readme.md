## Abstract

Managing sports and extracurricular activities in colleges is honestly a mess. Coaches use different Excel sheets, WhatsApp groups, or just pen and paper to track teams, match schedules, and player stats. Students constantly ask "when's the next match?" or "how do I join the cricket team?" because there's no proper system in place. Achievements and tournament wins just get forgotten after a while.

So, I decided to build a **Sports & Extracurricular Portal** that brings everything together in one place. On the student side, you can browse all available sports teams (Cricket, Football, Basketball, etc.), see upcoming match schedules, register for tryouts or tournaments, and even check your personal performance stats like runs scored or goals made. There's also an achievements section where you can see medal records, award winners, and team rankings — kind of like a Hall of Fame.

For coaches and faculty, there's an admin panel where they can create new teams, manage player rosters, schedule matches with date/time/venue, update live scores during games, and automatically generate tournament knockout brackets. No more manual tracking of who plays who in the semi-finals.

Technically, the portal is built with **React.js** and uses **Context API** for managing state across the app. For the tournament bracket visualization, I'm using the **react-brackets** library — it's simple but looks really clean. Player statistics are shown using **Recharts** (bar charts and leaderboards), and all match schedules are displayed using a calendar picker. The app is fully responsive, so it works on phones and desktops.

The whole idea is to make college sports management less painful, help students stay updated, and give coaches a proper tool to track everything without relying on scattered spreadsheets.
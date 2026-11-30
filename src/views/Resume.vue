<template>
  <div>
    <h1>My Experience</h1>

    <div class="full-content">
      <h2>Work experience</h2>

      <h3>Software Engineer (Gameplay/AI) - Visual Concepts</h3>
      <h4>November 2023 - Present (Novato, California, United States)</h4>

      <div class="paragraph">
        <p>
          Gameplay and AI engineer working across annual NBA 2K releases on Defensive AI systems
          (help/rotation logic, screen & double-team behavior, adaptive tuning) and interactive
          Drills / Learn2K training experiences.
        </p>

        <p><strong>Defensive AI Systems</strong></p>
        <ul>
          <li>
            <strong>Help, Rotations & Force Help/Recover:</strong> Developed and iterated on dynamic
            help-and-recover behaviors, help-table node/position flags (such as screen-taken,
            past-screen distance, roll/pop/cutter states, court range/zone, and off-ball pressure),
            custom filter pipelines, and rotation defender handoffs.
          </li>
          <li>
            <strong>Screen Defense, Double-Teams & Avoidance:</strong> Refined on-ball/off-ball
            screen navigation and avoidance angle/hysteresis logic, reused cutoff movement logic for
            double-team pursuit, tuned approach thresholds, and separated hedge force-switch tuning
            by hedge type.
          </li>
          <li>
            <strong>Adaptive AI, Zone & Practice Defense:</strong> Built 3D-interpolated defensive
            reaction delay scalers tied to difficulty sliders and player attributes, expanded adaptive
            grading/weights and multi-player matchup scoring, and worked on zone defense availability
            and practice/mode defensive settings.
          </li>
        </ul>

        <p><strong>Drills, Learn2K & Practice Modes</strong></p>
        <ul>
          <li>
            <strong>Learn2K Tutorials & Gameplay Commands:</strong> Implemented intermediate/advanced
            tutorials and recap tests across pick-and-roll, shooting, player-lock off-ball play and
            matchup switching, passing, rebounding, post play, quick hitters, and defensive moves,
            along with command/move checks, contextual tips, and round-restart state handling.
          </li>
          <li>
            <strong>Team Practice Scrimmage & Specialty Drills:</strong> Built the 5v5 Team Practice
            Scrimmage mode (playcalling, foul/free-throw rules, HUD/scorebug, progression hooks, and
            Coach's Clipboard state management) and developed/iterated on modes and drills including
            21, Power Up, Sign Out, and story/daily/putback/shooting drills.
          </li>
          <li>
            <strong>Facility & Progression Polish:</strong> Refactored practice facility VC bonus
            event pipelines, improved stadium collision/navigation and marker consistency, and tuned
            drill pacing and player feedback.
          </li>
        </ul>
      </div>
      <div style="clear: both;"></div>

      <h3>Software Engineer (Bullpen) - Visual Concepts</h3>
      <h4>January 2023 - November 2023 (Novato, California, United States)</h4>

      <div class="paragraph">
        <p>
          Rotational gameplay engineer on
          <a href="https://nba.2k.com/2k24" target="_blank" rel="noopener noreferrer"><strong>NBA 2K24</strong></a>,
          collaborating across multiple engineering teams on gameplay features and bug fixes.
        </p>
      </div>
      <div style="clear: both;"></div>

      <h3>Associate C++/Unity Engineer - Storm Flag Games</h3>
      <h4>July 2021 - December 2021 (Dedham, Massachusetts, United States)</h4>

      <div class="paragraph">
        <ul>
          <li>Developed game features for a classic retro fantasy MMORPG, including account appeal login and minimap highlight tiles, improving player experience across Windows, OSX, and Android platforms using C++, Java, and Python.</li>
          <li>Enhanced game testability by creating features to track game performance, save logs, and implement debug macros for recording and playback, increasing QA efficiency and reducing issue identification time.</li>
          <li>Resolved critical bugs such as incorrect player icon color in chat, missing entity highlights, and Android back button issues, ensuring a smooth and timely game environment.</li>
          <li>Improved version control and project management proficiency by using Git workflows and tools like Bitbucket, JIRA, and Confluence, enhancing team collaboration and development processes.</li>
        </ul>
      </div>
      <div style="clear: both;"></div>

      <h2>Education</h2>

      <h3>Northeastern University (2019 - 2022)</h3>
      <h4>Master of Science - Computer Science</h4>

    </div>
  </div>
</template>

<script lang="ts">
import Vue from "vue";

export default Vue.extend({
  name: "Resume",
});
</script>

<style scoped>
h2 {
  font-weight: 100;
  font-size: 2em;
  margin: 0px;
  padding: 0px;
  padding-top: 50px;
}
h3 {
  font-weight: 100;
  font-size: 1.6em;
  margin: 0px;
  padding: 0px;
  padding-top: 30px;
}
h4 {
  font-weight: 100;
  font-size: 1.3em;
  margin: 0px;
  padding: 0px;
  padding-top: 15px;
  font-style: italic;
}

.paragraph {
  max-width: 1200px;
}

.download-link {
  float:left;
  margin-right: 50px;
}

.full-content div {
  max-width: 800px;
}

.skill-set h3 {
  padding-bottom: 10px;
}

.photo img {
  height: 300px;
  width: 300px;
}

.tech-stack {
  font-style: italic;
}

.photo {
  margin-top: 50px;
  text-align: center;
}

@media only screen and (min-width: 620px){
  .paragraph {
    float: left;
  }

  .photo {
    float: left;
    padding: 30px;
    padding-left: 80px;
  }

  .skill-set {
    float: left;
    padding-right: 60px; 
  }
}
</style>
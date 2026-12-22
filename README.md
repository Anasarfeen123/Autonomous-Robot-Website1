# Autonomous Warehouse Robot: project website

> [!NOTE]
> This is an old copy and is no longer updated. The current site is at [autonom-rover-mic.onrender.com](https://autonom-rover-mic.onrender.com), and its code is in [Vision-based-Rover/Autonomous-Rover-Website](https://github.com/Vision-based-Rover/Autonomous-Rover-Website).

The website for AWR, a student project building a robot that learns to find its way around a warehouse. The navigation policy is trained in simulation with reinforcement learning (PPO); building the physical robot is the next phase.

![The AWR home page, with the headline "Trained to navigate. Built to scale."](docs/screenshot.png)

## Pages

| Page | What's on it |
|---|---|
| `index.html` | Overview, results and a video of the simulation |
| `hardware.html` | The planned parts, including a Raspberry Pi 4, 360° LiDAR and a camera |
| `architecture.html` | How the sensors, policy, safety guard and motors fit together |
| `industrial.html` | Where it could be used, and the roadmap |
| `team.html` | Who's working on what |

The figures on the site, such as 92% navigation accuracy, come from the simulation and not from a physical robot.

## Run it

It's plain HTML, CSS and JavaScript, so there's nothing to build:

```bash
git clone https://github.com/Anasarfeen123/Autonomous-Robot-Website1.git
cd Autonomous-Robot-Website1
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Team

Ramyashri S (project lead), Anas Arfeen (reinforcement learning), Monalisa Das (embedded and hardware), Susnata Mandal (computer vision) and Tejaswi Ealumalai (integration and testing).

## Licence

[MIT](LICENSE)

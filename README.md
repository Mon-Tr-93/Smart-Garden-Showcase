# Smart Garden

A small camera car drives around the garden and takes photos of the plants. AI on a laptop checks each photo and tells the owner which plants are sick, thirsty or need trimming, and where there is litter.

[Open the live site](https://gardenscout.mobserver.dev)

![Smart Garden home page, shown under its site name Garden Scout](preview.png)

## The problem

Looking after a garden takes time and experience. You have to check every plant yourself to notice disease, thirst or overgrowth, and problems are often found too late.

## What it detects

- **Sick plants**
- **Thirsty plants** from wilting
- **Plants that need trimming**
- **Litter** in the garden

The car only detects and reports. It doesn't water, trim or clean.

## How it works

- **The car.** A 4WD car with an ESP32-CAM streams video and photos to the laptop over Wi-Fi, and you drive it remotely.
- **Home cameras.** The system also checks photos from the home's security cameras every hour during the day.
- **The app.** A dashboard shows every finding with the marked photo, a history for each plant, and alerts in order of priority.

## Status

Built for a university competition. The app and the car work, and field testing in a real garden is ongoing.

## Built with

ESP32-CAM · Node.js · computer vision models on the laptop.

The source code is private.

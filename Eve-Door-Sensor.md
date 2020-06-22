This is how I use this project with the [Eve Door/Window](https://www.evehome.com/en/eve-door-window) sensor. It’s not the most elegant setup but works for my needs.

There are a couple of steps:

* Add the [`EzzGarageDoorSwitch`](https://github.com/ezzizzle/homebridge-garage-door-switch) accessory to Homebridge
* Add an [`HTTP-SWITCH`](https://www.npmjs.com/package/homebridge-http-switch) accessory that calls the `EzzGarageDoorSwitch` API when switched on/off
* Set up an automation in the home app that is triggered when the Eve Door sensor activates/deactivates that changes the state of the `HTTP-SWITCH` accessory

The relevant parts of my `config.json` file are shown below.

```json
  "accessories": [
      {
          "accessory": "EzzGarageDoorSwitch",
          "name": "Garage Door",
          "open": "python press_button.py && echo OPENING",
          "close": "python press_button.py && echo CLOSING",
          "state": "bash get_garage_status.sh",
          "pollStateTime": 15,
          "debug": true,
          "httpPort": 8965
      },
      {
          "accessory": "HTTP-SWITCH",
          "name": "GarageDoorState",
          "switchType": "toggle",
          "onUrl": {
              "url": "http://127.0.0.1:8965/open",
              "method": "PUT"
          },
          "offUrl": {
              "url": "http://127.0.0.1:8965/closed",
              "method": "PUT"
          }
      }
  ]
```

And this is the automation example from the Home app.

![Automation Image](./images/automation.jpeg)



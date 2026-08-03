# Difference between register() and boot()

## Source Notes

### Service Container

- register():
- Used to register services and bindings in the Service Container.
- Runs during the container setup.
- boot():
- Used for logic that runs after all services are registered.
- Used for events, observers, routes, etc.

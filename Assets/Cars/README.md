# Amethyst Garage encrypted modules

Upload this folder's contents to the repository. Keep the `vehicles/` folder layout.

Each vehicle file contains AES-256-CBC encrypted Luau with a unique IV and an HMAC-SHA256 authentication tag. The client loads one selected vehicle at a time.

Do not upload the private keys or the private V3 loader. They are distributed separately.

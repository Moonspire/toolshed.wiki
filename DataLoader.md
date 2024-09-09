The DataLoader reads all server Toolshed files to get a master list of paths for DataFileHandlers to process.

All DataFileHandlers **must** be registered by passing `DataLoader.addPackDataHandler` a key to denote what part of the Toolshed file the handler processes and the handler itself.
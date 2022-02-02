Provides TRM import functionality into Blender via `File -> Import - Track Render Mesh (.trm)`.

It's reccomended that you import a TRM instead of an OBJ as our importer will correctly convert the mesh into quads and merge the vertices, enabling edge loop selections along the track for various modeling purposes.

# Import Settings
### As Quads
The TRM will be quadrified on import. TRM is a strict format so this will convert the mesh to quads correctly without having to make any guesses.

### Merge Vertices
Whether vertices should be merged on import. Useful alongside As Quads for selecting edge loops and generally working with the imported mesh.

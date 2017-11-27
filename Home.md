Welcome to the Element-99-SDK wiki!

The Element 99 Engine supports:
    * -External Maps. Unlike other GM:S 3D engines.
        * -Maps stored in easy-to-read JSON format.
*         -Scripts are also stored in JSON/INI files for easy modding.
*         -External Textures and Models can be used. Just about every resource in the game is loaded from a folder rather than being packed into the .exe. This makes Modability, Custom Maps, and allows for custom map editing. softwares to be used.
    -AABB Collision Detection.
    -Quake/Source movement mechanics, allowing for bunnyhopping, strafing, and rocket jumping.
    -Graphics:
        -OpenGL ES shaders are used which support for all platforms.
        -Various shader options to choose from.
            -Cube mapping to get reflections.
            -Normal Mapping* and Diffuse Mapping and Specular Mapping. *Normal maps must be in world space not tangent space.
        -Lightmapping to get nice lighting with fast in-game performance.
        -Shaders that can combine multiple textures together to create a high resolution super texture. This allows map developers to circumvent the standard 1024x1024px texture limit and create high resolution level elements.

Several other open source apps are being developed to aid content creation:
    -MapPreviewer: A basic program that allows you to inspect and fly around maps as you type them into JSON.
    -MapEditor: A higher level program that allows you to make maps with a GUI like the Hammer Editor. It is still in progress, so far it allows for the user to place floors, walls, and blocks but does not allow for configuring textures, shaders, or collision blocks yet.
    -Poser: This program is used for designing HUDS, and positioning view-models and creating view-model animations.
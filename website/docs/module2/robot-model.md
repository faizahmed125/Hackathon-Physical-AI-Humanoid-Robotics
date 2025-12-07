# Creating a Robot Model

This chapter will cover the basics of creating a URDF robot model for use in Gazebo.

![Placeholder for URDF Diagram](/img/urdf_diagram.svg)

## URDF Basics

URDF (Unified Robot Description Format) is an XML format for representing a robot model.

```xml
<!-- This is a placeholder for a simple URDF file. -->
<robot name="simple_robot">
  <link name="base_link">
    <visual>
      <geometry>
        <box size="1 1 1" />
      </geometry>
    </visual>
  </link>
</robot>
```

## Practice Tasks

1.  Create a URDF file for a simple two-wheeled robot.
2.  What is the difference between a link and a joint in URDF?

This is a discovery I made about creating volleyball physics in Unity. In no means am I the first to discover it, I am certain that many before me have created similar systems, but this is something that I believe I have a degree of insight in. This page will be an explanation of the code in Player.cs that manages the volleyball physics. Please refer to https://github.com/brian-feng/Volleyball-Simulator/blob/main/Assets/Scripts/Player.cs for the full code. This is not exactly a blog post but I figure this serves the purpose of a public platform and is somewhat more relevant, though this admittedly is not very likely to be found by prospective learners. 

First, we must do some math.


<img width="569" alt="image" src="https://github.com/brian-feng/Volleyball-Simulator/assets/42507580/e65f7c0d-af69-4d3d-ab28-cf24288a1335">

This is a 2 dimensional description of the problem. The player is looking at a place on the world and wants the volleyball to go in that direction. In other words, the volleyball should reflect off the line that connects it to the player. This is done by the function GetReflection()


    private Vector3 GetReflection()
    {
        // Math from https://www.youtube.com/watch?v=bsLFIPoBPEQ
        Vector3 volleyballVector = transform.position - volleyball.transform.position;
        Vector3 planeTangent = Vector3.Cross(volleyballVector, -1 * Camera.main.transform.forward);
        Vector3 planeNormal = Vector3.Cross(planeTangent, volleyballVector);
        Vector3 reflected = Vector3.Reflect(-1 * Camera.main.transform.forward, planeNormal);
        return reflected.normalized;
    }

First we create a vector that is equal to the direction of the volleyball relative to the player. Then we find planeTangent, which holds a vector that is perpendicular to both the vector where the player is looking and volleyballVector. Then, we have planeNormal, which needs to be perpendicular to the planeTangent and volleyBall vector. Finally, we have reflected, which reflects the planeNormal vector such that it points towards the place where the camera is looking. Also, the vector is normalized for future convenience. 

<img width="539" alt="image" src="https://github.com/brian-feng/Volleyball-Simulator/assets/42507580/d62a0f70-71ee-496c-bcf9-f206ba2b960f">

This image demonstrates the math in 2 dimensions. v1 is volleyballVector, v3 is planeNormal and v4 is reflected. 


Alongside this function I have getPower() which dictates the velocity at which the ball is sent based on how close the player is to the ball. This is to mimic real life arm reach. 

    private float GetPower()
    {
        float x = Vector3.Distance(volleyball.transform.position, transform.position);
        float y = -Mathf.Abs(x - idealDistance)/3 + 1;
        float power = y * maxPower;
        power = Mathf.Clamp(power, 0, maxPower);
        return power;
    }

x is the distance between the player and the volleyball. y is a function that calculates how different this number is from the idealDistance that the ball should be at for maximum power. Note that ideaDistance in my case is 3. You can shift around some of the constants, but this is what I came up with. power is just a factor that y is multiplied from to make the ball generally move faster. Finally, power is clamped between 0 and the maximum power, just to make sure it doesn't have any crazy unintended effects. 

This is then combined in HitBall(), which just seeks player input then runs these two functions.

    private void HitBall()
    {
        if (!waiting)
        {
            StartCoroutine(Cooldown());
            float power = GetPower();
            if (power > 0)
            {
                Rigidbody rb = volleyball.GetComponent<Rigidbody>();
                rb.velocity = GetReflection() * power;
            }
        }
    }

I hope this "blog post" is helpful to an aspiring volleyball simulator creator in the future. Thank you for reading.
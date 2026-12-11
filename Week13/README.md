# ComputerAsAMedium
### This is a repo for the Computer As A Medium Fall 2026.

### Group Name: [Mac and Patch]

### Group Members: [Amir and Deanna]



### Task 1 & 2 completed by Dea

using UnityEngine;
using TMPro;

public class NPC1 : MonoBehaviour
{
    public TextMeshProUGUI npc1text;
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        npc1text.enabled = false;
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    void OnTriggerEnter2D(Collider2D other)
    {
        if (!other.CompareTag("Player")) return;

        npc1text.enabled = true;
    }

    void OnTriggerExit2D(Collider2D other)
    {
        if (!other.CompareTag("Player")) return;

        npc1text.enabled = false;
    }
}


using UnityEngine;
using TMPro;

public class NPC2 : MonoBehaviour
{
    public TextMeshProUGUI npc2text;
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        npc2text.enabled = false;
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    void OnTriggerEnter2D(Collider2D other)
    {
        if (!other.CompareTag("Player")) return;

        npc2text.enabled = true;
    }

    void OnTriggerExit2D(Collider2D other)
    {
        if (!other.CompareTag("Player")) return;

        npc2text.enabled = false;
    }
}


### Amir Task 3

using UnityEngine;
using TMPro;

public class NPC3 : MonoBehaviour
{
    public TextMeshProUGUI npc3text;
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        npc3text.enabled = false;
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    void OnTriggerEnter2D(Collider2D other)
    {
        if (!other.CompareTag("Player")) return;

        npc3text.enabled = true;
    }

    void OnTriggerExit2D(Collider2D other)
    {
        if (!other.CompareTag("Player")) return;

        npc3text.enabled = false;
    }
}

Amir created task 3 Dea made task 1 and 2 Video: https://www.youtube.com/watch?v=17cAqXvJu_s
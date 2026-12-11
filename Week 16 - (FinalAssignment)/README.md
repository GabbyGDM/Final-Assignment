# Computer as a Medium
# Week 16 - Final Assignment

### Group Name: [N/A] (Just me!)
### Group Members:  Gabrielle Goover

# Youtube/VideoLink:  https://youtu.be/fhwOpWgobnQ 
## Build Link:  https://drive.google.com/file/d/1_t7Irue67RfHgBP3XC1vDjITNI6V2TMj/view?usp=drive_link 


## Modified Scripts (all made by me, Gabrielle Goover):


### Shield Pickup

using UnityEngine;
using static UnityEngine.Rendering.DebugUI;

public class ShieldPickup : MonoBehaviour
{
    public GameObject shield;
    public GameObject shieldHeldPrefab;
    public bool shieldEnabled = false;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {

    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            shieldEnabled = true;
            shield.SetActive(false);
            shieldHeldPrefab.SetActive(true);

            
        }
    }
}


### Shield Behaviour

using TMPro;
using UnityEngine;
using UnityEngine.InputSystem;

public class ShieldBehaviour : MonoBehaviour
{
    public int shieldHealth = 50;
    public TMP_Text shieldhealthText;

    //public GameObject projectile;

    //public SpriteRenderer spriteRenderer;

    //public GameObject shield;
    //public GameObject shieldHeldPrefab;
    public bool shieldEnabled = false;

    //public bool hasHit = false;
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        shieldhealthText.text = "Shield Health: " + shieldHealth;
    }

    // Update is called once per frame
    void Update()
    {
         shieldhealthText.text = "Shield Health: " + shieldHealth;

        if (Keyboard.current.aKey.isPressed && (shieldEnabled == true))
        {
            transform.eulerAngles = new Vector3(0f, 0f, 0f);
            transform.localScale = new Vector3(-1f, 1f, 1f);
        }
        else if (Keyboard.current.dKey.isPressed && (shieldEnabled == true))
        {
            transform.eulerAngles = new Vector3(0f, 0f, 0f);
            transform.localScale = new Vector3(1f, 1f, 1f);
        }

        else if (Keyboard.current.wKey.isPressed && (shieldEnabled == true))
        {
            transform.localScale = new Vector3(1f, 1f, 1f);
            transform.eulerAngles = new Vector3(0f, 0f, 0f);
            transform.eulerAngles = new Vector3(0f, 0f, 90f);
        }
        else if (Keyboard.current.sKey.isPressed && (shieldEnabled == true))
        {
            transform.localScale = new Vector3(1f, 1f, 1f);
            transform.eulerAngles = new Vector3(0f, 0f, 0f);
            transform.eulerAngles = new Vector3(0f, 0f, -90f);
        }


    }

    private void OnTriggerEnter2D(Collider2D other)
    {

        if (other.CompareTag("Player"))
        {
            shieldHealth -= 10;
            other.gameObject.SetActive(false);

            if (shieldHealth <= 0)
            {
                gameObject.SetActive(false);
            }
        }

    }

}


### Game Manager

using System.Collections;
using UnityEngine;

public class GameManager : MonoBehaviour
{
    public PlayerHealth playerHealth;
    public GameObject player;
    public GameObject gameOverUI;

    public Enemy enemyHealth;
    public GameObject winUI;

    public GameObject tryHarderUI;

    public SwitchScene switchSceneScript;
    private bool isGameOver = false;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {

    }
    // Update is called once per frame
    void Update()
    {
        GameEnd();
    }
    void GameEnd()
    {
        if (playerHealth.health <= 0 && isGameOver == false)
        {
            isGameOver = true;
            StartCoroutine(BeforeEnd());
        }

        else if (enemyHealth.enemyHealth <= 0)
        {
            isGameOver = true;
            StartCoroutine(BeforeWin());
        }
    }

    IEnumerator BeforeEnd()
    { 
        playerHealth.healthText.text = "Health: 0";
        player.SetActive(false);
        //gameOverUI.SetActive(true);

        tryHarderUI.SetActive(true);
        yield return new WaitForSeconds(3f);
        tryHarderUI.SetActive(false);
        gameOverUI.SetActive(false);
        switchSceneScript.SwitchScenes();
    }

    IEnumerator BeforeWin()
    {
        player.SetActive(false);
        yield return new WaitForSeconds(0.15f);
        winUI.SetActive(true);
        yield return new WaitForSeconds(5f);
        switchSceneScript.SwitchScenes();
    }
}

### Point System

using TMPro;
using UnityEngine;

public class PointSystem : MonoBehaviour
{
    public int points = 0;
    public TMP_Text pointsText;

    public Enemy enemyHealth;
    //public Enemy hasHit;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        pointsText.text = "Points: " + points;
    }
    // Update is called once per frame
    void Update()
    {
        Add();
        pointsText.text = "Points: " + points;
    }

    void Add()
        {
        if (enemyHealth.enemyHealth <= 0)
            {
                points += 50;
            }

    }
}


### Enemy Attack

using Unity.VisualScripting;
using UnityEngine;

public class EnemyAttack : MonoBehaviour
{
    //public GameObject projectile;

    public PlayerHealth playerHealth;
    public Enemy enemyHealth;
    public bool hasHit = false;

    public ShieldBehaviour shieldHealth;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
    }
    // Update is called once per frame
    void Update()
    {
        
    }
    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player") && hasHit == false)
        {
            playerHealth.health -= 10;
            
        }

        if (other.CompareTag("Enemyattack") && hasHit == false)
        {
            shieldHealth.shieldHealth -= 10;
            Destroy(gameObject);
        }


        if (enemyHealth.enemyHealth <= 0)
        {
            Destroy(gameObject);
        }
    }    
}


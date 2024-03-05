## ✔️ Enemy S, M, L
- 소형 기체(Enemy S)는 플레이어를 향해 총알을 한 발 씩 발사
- 중형 기체(Enemy M)는 빠른 속도로 날아오며 자폭을 시도
- 대형 기체(Enemy L)는 느린속도로 날아오지만 체력이 높으며 총알을 한번에 2발씩 발사
- 총알이나 적 기체는 오브젝트 풀로 끌어옴
## ✔️ Boss
- 보스 기체(Enemy B)는 높은체력과 4가지의 패턴으로 총알을 발사하지만 느린 속도로 날아옴

## 💻 Code
<details>
<summary>Enemy.cs</summary>
<pre>
<code>
using System;
using System.Collections;
using System.Collections.Generic;
using TMPro;
using UnityEngine;

public class Enemy : MonoBehaviour
{
    public string enemyName;
    public float speed;
    public float power;
    public int health;
    public Sprite[] sprites;

    public float maxShotDelay;
    public float curShotDelay;


    public GameObject PassiveItem;
    public GameObject bulletObjA;
    public GameObject bulletObjB;
    public GameObject player;
    public GameObject bulletDmg;
    public ObjectManager objectManager;
    SpriteRenderer spriteRenderer;
    Rigidbody2D rigid;
    [SerializeField] private List<CharacterStats> statsModifier;


    public int patternIndex;
    public int curPatternCount;
    public int[] maxPatternCount;

    public int level = 1;
  
    Animator anim;


    [SerializeField] private TextMeshPro CurrentHpTxt;
    private void Awake()
    {
        spriteRenderer = GetComponent<SpriteRenderer>();
        
        if (enemyName == "B")
            anim = GetComponent<Animator>();

    }

    void OnEnable()
    {
        if (DataManager.I != null)
        {
            level = DataManager.I.level;
        }
        switch (enemyName)
        {
            case "B":
                health = 3000 * level;
                CurrentHpTxt.text = health.ToString();
                Invoke("Think", 2);
                break;
            case "L":
                health = 600 * level;
                CurrentHpTxt.text = health.ToString();
                break;
            case "M":
                health = 100 * level;
                CurrentHpTxt.text = health.ToString();
                break;
            case "S":
                health = 10 * level;
                CurrentHpTxt.text = health.ToString();
                break;

        }
    }

    private void Update()
    {
        if (enemyName == "B")
            return;

        Fire();
        Reload();
    }
    void Think()
    {
        if (!gameObject.activeSelf)
            return;

        Rigidbody2D rigid = GetComponent<Rigidbody2D>();

        patternIndex = patternIndex == 3 ? 0 : patternIndex + 1;
        curPatternCount = 0;

        switch (patternIndex)
        {
            case 0:
                FireFoward();
                break;
            case 1:
                FireShot();
                break;
            case 2:
                FireArc();
                break;
            case 3:
                FireAround();
                break;
        }
    }

    void FireFoward()
    {
        GameObject bulletR = objectManager.MakeObj("BulletBossA");
        bulletR.transform.position = transform.position + Vector3.right * 1f;
        GameObject bulletL = objectManager.MakeObj("BulletBossA");
        bulletL.transform.position = transform.position + Vector3.left * 1f;
        GameObject bulletRR = objectManager.MakeObj("BulletBossA");
        bulletRR.transform.position = transform.position + Vector3.right * 2f;
        GameObject bulletLL = objectManager.MakeObj("BulletBossA");
        bulletLL.transform.position = transform.position + Vector3.left * 2f;

        Rigidbody2D rigidR = bulletR.GetComponent<Rigidbody2D>();
        Rigidbody2D rigidL = bulletL.GetComponent<Rigidbody2D>();
        Rigidbody2D rigidRR = bulletRR.GetComponent<Rigidbody2D>();
        Rigidbody2D rigidLL = bulletLL.GetComponent<Rigidbody2D>();

        rigidR.AddForce(Vector2.down * 8, ForceMode2D.Impulse);
        rigidL.AddForce(Vector2.down * 8, ForceMode2D.Impulse);
        rigidRR.AddForce(Vector2.down * 8, ForceMode2D.Impulse);
        rigidLL.AddForce(Vector2.down * 8, ForceMode2D.Impulse);

        curPatternCount++;

        if (curPatternCount < maxPatternCount[patternIndex]) {
            Invoke("FireFoward", 2);}
        else
            Invoke("Think", 3);

    }

    void FireShot()
    {
        for (int index = 0; index <5; index++)
        {
            GameObject bullet = objectManager.MakeObj("BulletEnemyB");
            bullet.transform.position = transform.position;

            Rigidbody2D rigid = bullet.GetComponent<Rigidbody2D>();
            Vector3 dirVec = player.transform.position - transform.position;
            Vector3 ranVec = new Vector3(UnityEngine.Random.Range(-2f, 2f), UnityEngine.Random.Range(0f, 2f));
            dirVec += ranVec;
            rigid.AddForce(dirVec.normalized * 5, ForceMode2D.Impulse);
        }
       

        curPatternCount++;

        if (curPatternCount < maxPatternCount[patternIndex])
        {
            Invoke("FireShot", 3.5f);
        }
        else
            Invoke("Think", 3);
    }
    void FireArc()
    {
        GameObject bullet = objectManager.MakeObj("BulletEnemyA");
        bullet.transform.position = transform.position;
        bullet.transform.rotation = Quaternion.identity;

        Rigidbody2D rigid = bullet.GetComponent<Rigidbody2D>();
        Vector2 dirVec = new Vector2(Mathf.Sin(Mathf.PI*10*curPatternCount/maxPatternCount[patternIndex]), -1);
        rigid.AddForce(dirVec.normalized * 5, ForceMode2D.Impulse);

        curPatternCount++;

        if (curPatternCount < maxPatternCount[patternIndex])
        {
            Invoke("FireArc", 0.15f);
        }
        else
            Invoke("Think", 3);
    }
    void FireAround()
    {
        int roundNumA = 50;
        int roundNumB = 40;
        int roundNum = curPatternCount%2 == 0 ? roundNumA : roundNumB;
        for (int index = 0; index < roundNumA; index++)
        {
            GameObject bullet = objectManager.MakeObj("BulletBossB");
            bullet.transform.position = transform.position;
            bullet.transform.rotation = Quaternion.identity;

            Rigidbody2D rigid = bullet.GetComponent<Rigidbody2D>();
            Vector2 dirVec = new Vector2(Mathf.Sin(Mathf.PI * 2 * index / roundNum), MathF.Cos(Mathf.PI * 2 * index / roundNum));
            rigid.AddForce(dirVec.normalized * 5, ForceMode2D.Impulse);

            Vector3 rotVec = Vector3.forward * 360 * index / roundNumA + Vector3.forward * 90;
            bullet.transform.Rotate(rotVec);
        }
        

        curPatternCount++;

        if (curPatternCount < maxPatternCount[patternIndex])
        {
            Invoke("FireAround", 0.7f);
        }
        else
            Invoke("Think", 3);
    }

    void Reload()
    {
        curShotDelay += Time.deltaTime;
    }

    void Fire()
    {
        if (curShotDelay < maxShotDelay)
            return;

        if (enemyName == "S")
        {
            GameObject bullet = objectManager.MakeObj("BulletEnemyA");
            bullet.transform.position = transform.position;

            Rigidbody2D rigid = bullet.GetComponent<Rigidbody2D>();
            Vector3 dirVec = player.transform.position - transform.position;
            rigid.AddForce(dirVec.normalized * 5, ForceMode2D.Impulse);
        }
        else if (enemyName == "L")
        {
            GameObject bulletR = objectManager.MakeObj("BulletEnemyB");
            bulletR.transform.position = transform.position + Vector3.right * 0.3f;
            GameObject bulletL = objectManager.MakeObj("BulletEnemyB");
            bulletL.transform.position = transform.position + Vector3.left * 0.3f;

            Rigidbody2D rigidR = bulletR.GetComponent<Rigidbody2D>();
            Rigidbody2D rigidL = bulletL.GetComponent<Rigidbody2D>();

            Vector3 dirVecR = player.transform.position - (transform.position + Vector3.right * 0.3f);
            Vector3 dirVecL = player.transform.position - (transform.position + Vector3.right * 0.3f);

            rigidR.AddForce(dirVecR.normalized * 10, ForceMode2D.Impulse);
            rigidL.AddForce(dirVecL.normalized * 10, ForceMode2D.Impulse);
        }

        curShotDelay = 0;
    }

    void OnHit(int dmg)
    {
        health -= dmg;
        if (enemyName == "B")
        {
            anim.SetTrigger("OnHit");
        }
        //spriteRenderer.sprite = sprites[1];
        Invoke("ReturnSprite", 0.1f);
        ChangeHealthText();
        
        
        if (health <= 0)
        {
            gameObject.SetActive(false);
            switch (enemyName)
            {
                case "L":
                    BulletDmgUP(1);
                    break;
                case "M":
                    BulletDmgUP(1);
                    break;
                case "S":
                    BulletDmgUP(1);
                    break;

            }
            if (enemyName == "B")
            {
                Instantiate(PassiveItem);
                Time.timeScale = 0f;
            }
            return;
        }

    }

    //GameObject playerObject = GameObject.FindGameObjectWithTag("Player");

    //    OnPickedUp(playerObject);

    public void ChangeHealthText()
    {
        CurrentHpTxt.text = health.ToString();
    }
    void ReturnSprite()
    {
        spriteRenderer.sprite = sprites[0];
    }

    void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.gameObject.tag == "BorderBullet" && enemyName != "B")
        {
            gameObject.SetActive(false);
        }
        else if (collision.gameObject.tag == "PlayerBullet")
        {
            Bullet bullet = collision.gameObject.GetComponent<Bullet>();
            OnHit(bullet.dmg);

            collision.gameObject.SetActive(false);
        }
        else if (collision.gameObject.tag == "Player")
        {
            HealthSystem healthSystem = collision.GetComponent<HealthSystem>();
            if (healthSystem != null)
            {
                healthSystem.ChangeHealth(-health);
                gameObject.SetActive(false);
                if(enemyName == "B")
                {
                    if(healthSystem.CurrentHealth > 0)
                    {
                        Instantiate(PassiveItem);
                        Time.timeScale = 0f;
                    }
                }
            }
        }
    }


    void BulletDmgUP(int Up)
    {

        bulletDmg.GetComponent<Bullet>().dmg += Up;

    }
   
}
</code>
</pre>
</details>

## ✔️ 적 유닛 커스텀 배치 기능
- 텍스트 파일을 이용하여 원하는 시간에 원하는 유닛 생성

## 💻 Code
<details>
<summary>ReadSpawnFile</summary>
<pre>
<code>
void ReadSpawnFile()
{
    // 변수 초기화
    spawnList.Clear();
    spawnIndex = 0;
    spawnEnd = false;

    // 리스폰 파일 읽기
    TextAsset textFile = Resources.Load("Stage 0") as TextAsset;
    StringReader stringReader = new StringReader(textFile.text); //파일 내의 문자열 데이터 읽기 클래스

    while (stringReader != null)
    {
        string line = stringReader.ReadLine();

        if (line == null)
            break;

        // 리스폰 데이터 생성
        Spawn spawnData = new Spawn();
        spawnData.delay = float.Parse(line.Split(',')[0]);
        spawnData.type = line.Split(',')[1];
        spawnData.point = int.Parse(line.Split(',')[2]);
        spawnList.Add(spawnData);
    }
    // 텍스트 파일 닫기
    stringReader.Close();

    // 첫번째 스폰 딜레이 적용
    nextSpawnDelay = spawnList[0].delay;
}
</code>
</pre>
</details>
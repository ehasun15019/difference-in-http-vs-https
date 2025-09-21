  <h1>HTTP vs HTTPS — প্রধান পার্থক্য</h1>
  <table>
    <caption>HTTP এবং HTTPS তুলনামূলক টেবিল</caption>
    <thead>
      <tr>
        <th>বৈশিষ্ট্য</th>
        <th>HTTP</th>
        <th>HTTPS</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>পূর্ণ নাম</td>
        <td>HyperText Transfer Protocol</td>
        <td>HyperText Transfer Protocol Secure (HTTP over TLS/SSL)</td>
      </tr>
      <tr>
        <td>URL শুরু</td>
        <td><code>http://</code></td>
        <td><code>https://</code></td>
      </tr>
      <tr>
        <td>ডিফল্ট পোর্ট</td>
        <td>80</td>
        <td>443</td>
      </tr>
      <tr>
        <td>এনক্রিপশন</td>
        <td>না — পাঠানো ডেটা প্লেন টেক্সট</td>
        <td>হ্যাঁ — TLS/SSL দিয়ে এনক্রিপ্টেড</td>
      </tr>
      <tr>
        <td>ডেটা ইন্টেগ্রিটি</td>
        <td>বলা যায় না — মাঝপথে বদলানো সম্ভব</td>
        <td>হ্যাঁ — ম্যানইনদ্য মিডল আক্রমণ প্রতিরোধে সহায়ক</td>
      </tr>
      <tr>
        <td>প্রমাণীকরণ (Authentication)</td>
        <td>না</td>
        <td>হ্যাঁ — সার্ভারের সনাক্তকরণ (CA সিগনেচার)</td>
      </tr>
      <tr>
        <td>ব্রাউজার আচরণ</td>
        <td>অনেক ব্রাউজার "নিরাপদ নয়" দেখাতে পারে</td>
        <td>লক আইকন দেখায়; ব্রাউজার ভেরিফাই করে</td>
      </tr>
      <tr>
        <td>SEO/র‍্যাংকিং</td>
        <td>কম সুবিধা</td>
        <td>গুগলসহ সার্চ ইঞ্জিনে অল্প হলেও সহায়ক</td>
      </tr>
      <tr>
        <td>ব্যবহার (প্রস্তুত)</td>
        <td>স্ট্যাটিক বা অ-সেন্সিটিভ পেজ (কমই সুপারিশকৃত)</td>
        <td>লগইন, পেমেন্ট, API, সম্পূর্ণ সাইটের জন্য সুপারিশকৃত</td>
      </tr>
      <tr>
        <td>সার্টিফিকেট লাগবে?</td>
        <td>না</td>
        <td>হ্যাঁ — SSL/TLS সার্টিফিকেট (Let's Encrypt ইত্যাদি থেকে ফ্রি পাওয়া যায়)</td>
      </tr>
    </tbody>
  </table>
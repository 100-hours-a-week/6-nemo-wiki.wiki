<h3>배경</h3>
<ul>
<li>현재 배포 방식은 완전 수동 (Big Bang) 배포로, CI/CD 자동화가 구축되지 않은 상태이다.</li>
<li>클라우드 파트가 배포를 전담하고 있으면, 개발 파트 담당자는 개발 완료 후 배포 요청만 진행한다.</li>
</ul>
<h3>기존 설계와의 차이점</h3>
<ul>
<li>설계 초기에는 로컬 환경에서 샘플 백엔드 애플리케이션으로 배포 테스트를 진행했다.</li>
<li>이 과정에서는 <code>scp</code>로 JAR 파일을 전송하는 방식도 <strong>크게 불편하지 않다고 판단</strong>했다.</li>
<li>그러나 실제 서비스 개발 및 운영에 들어가면서,
<ul>
<li>JAR 파일 전달 및 서버 상태 확인 등 추가적인 커뮤니케이션 비용이 발생</li>
<li>서버가 꺼져 있으면 배포가 지연되는 문제</li>
</ul>
</li>
<li>이러한 문제로 서버 내 직접 빌드로 전략을 변경했다.</li>
</ul>
<h3>왜 서버에서 직접 빌드하나?</h3>
<ol>
<li><strong>간단한 커뮤니케이션 흐름 유지</strong>
<ul>
<li>백엔드 개발자는 단순히 클라우드 파트에 “배포 요청”만 하면 됨</li>
<li>별도의 JAR 파일 전달 (<code>scp</code> , <code>sftp</code> 등) 과정 생략</li>
</ul>
</li>
<li><strong>서버 접근 상태와 무관한 개발 환경 유지</strong>
<ul>
<li>서버가 꺼져 있어도 개발자는 신경 쓸 필요 없음</li>
<li>서버만 켜지면 클라우드 담당자가 클론 or 풀/빌드/배포 진행</li>
</ul>
</li>
<li><strong>추후 CI/CD 도입 시 자연스러운 전환 가능</strong>
<ul>
<li>현재는 수동 배포이지만, 추후 Push 트리거 기반 완전 자동화로 전환 예정</li>
<li>현재의 배포 플로우는 임시적인 선택</li>
</ul>
</li>
</ol>
<h3>단점</h3>
<ul>
<li>
<p>서버 리소스 사용량 증가</p>
<ul>
<li>빌드 작업으로 기존의 VM 스펙으로는 CPU, Disk, Memory 등 소모 심화
<ul>
<li>cf) Netdata 모니터링을 통해 CPU가 최대 90% 이상까지 올라가는 것을 확인</li>
</ul>
</li>
<li>특히 Spring Boot 프로젝트 빌드 시 리소스 사용량 급증</li>
</ul>
</li>
<li>
<p>이에 따라서 VM 사양 업그레이드 진행</p>

구분 | 사양 변경
-- | --
Before | e2-medium (2vCPU, 4GB RAM)
After | e2-standard-4 (4vCPU, 8GB RAM)


</li>
</ul>
<h3>향후 계획</h3>
<ul>
<li>CI/CD 도입 시,
<ul>
<li>빌드(GitHub Actions Server) → GCS 업로드 → 서버 Pull &amp; Deploy 방식으로 전환</li>
<li>서버 빌드 부하 제거 및 자동화 구축</li>
</ul>
</li>
</ul>
<!-- notionvc: 2fb4e212-ca9f-42db-abc8-1305b74c0226 -->